# GAACE_Core: Value Expressions Review and Decision

**Date:** 2026-10-11
**Status:** Decided. Only the bug fixes in section 4 are being implemented now. The feature work in section 6 is deferred.
**Scope:** `commandProcessor`, `ringBuffer`, `charAllocate`

## 1. Summary

The MFT firmware's `SetTWvoltage` accepts three kinds of value argument: a plain number, a relative change (`+=n`, `-=n`), and a conditional (`>n|a|b`, whose actions can be a value, a relative change, or a command). The question was whether to move that capability into GAACE_Core so any firmware can use it.

Reading the Core source for that purpose turned up two real bugs in existing code. The decision is:

1. **Fix the two bugs now** (section 4).
2. **Defer the feature** (section 6). Value-only expressions are probably worth building later, after a timing baseline exists. Command actions inside a set value are deferred until a second product needs them.

## 2. Basis and limits of this review

This review is from reading source, not from compiling or running anything. Files read in full: `commandProcessor.h/.cpp`, `RingBuffer.h/.cpp`, `charAllocate.h/.cpp`. From the MFT repo, the README and `src/MFT.cpp` up to `setFwdPS` (the file is truncated in the viewer I used). I did not read MFT's `Serial.cpp`, so how MFT's `executeCommand` queues commands is inferred from its comments. Behavior claims below should be confirmed by the regression tests in section 5 before being relied on.

## 3. Findings in current Core code

### 3.1 Stack overflow on long set arguments (bug, fixing)

`commandProcessor::processCommand` declares `char token[MAXTOKEN]` (`MAXTOKEN` is 20) and reads set arguments with `rb->getToken(token, DELIM)`. The default `maxLen` of `getToken` is 64, so any argument of 20 or more characters writes past the buffer. This affects the set paths of `CMDstr`, `CMDint`, `CMDfloat`, `CMDdouble`, `CMDbool` and `CMDbyte`.

`listCommand` (the `HELP` command) has the same problem: `CP->rb->getToken(CP->cmd, DELIM)` reads up to 63 characters into the 20-byte `cmd[]` member, overrunning into the neighboring members (`echo`, `mute`, `caseSensitive`, `numArgs`). The main command-name read in `processCommands` is correctly bounded with `MAXTOKEN`.

### 3.2 Unchecked `sscanf` in `getValue(int*)` and `getValue(uint32_t*)` (bug, fixing)

Both overloads call `sscanf` and ignore the return value. On a non-numeric token the local (`i` or `u`) is never assigned and its uninitialized value is returned as a valid result. `getValue(float*)` does not have this problem because it uses `String::toFloat()`, which returns 0.0 on garbage (see 3.4).

### 3.3 Allocator behavior that matters to the fix

- `commandProcessor` creates `charAllocate(512)`. Each block carries a 2-byte header, so the longest single token is roughly 509 bytes.
- `charAllocate::free()` only clears the alloc flag. Nothing calls `defrag()`, and `allocate()` is first-fit with no coalescing. A handler that makes several `getValue` calls of different sizes in one line can fail an allocation while enough total space is free.
- `ca->clear()` runs at the end of every `processCommands()`. Anything allocated in one command line is gone by the next, so a missed `free()` can leak only within a line.

### 3.4 Other observations (not being changed now)

| Observation | Where |
|---|---|
| `getValue(char**)` consumes a second delimiter after `getToken` already consumed one. Empty fields (`CMD,a,,b`) are skipped, and on the last token of a line it peeks at the first character of the next buffered line. | `commandProcessor::getValue(char**)` |
| `options` matching for `CMDstr` and `getValue(char**)` uses `strstr`, so any substring of the options string is accepted (token `A` matches options `ABC`). | `processCommand`, `getValue(char**)` |
| `CMDbyte` has no range check. `CMDdouble` ignores `options`. `CMDint`/`CMDfloat` reject out-of-range values (NAK). | `processCommand` |
| `getValue(float*)` and `CMDfloat` accept non-numeric input as 0.0, and numeric parses accept trailing garbage (`12abc` parses as 12). | `String::toFloat()`, `sscanf` |
| `;` is an end-of-line character by default (`EOLchars = ";\n\r"`). It can never appear inside an argument, and `executeLine()` shares the default. | `ringBuffer` |
| `executeLine()` constructs a `ringBuffer` (one `new char[]` plus two `String` members) and runs a full `processCommands()` per call. Not a problem for occasional calls. | `commandProcessor::executeLine` |
| `findCommand()` builds an Arduino `String` on every command line. | `commandProcessor::findCommand` |
| `CMDstr` copies into its target with `strcpy` and the Command table has no destination size field. | `processCommand` |

## 4. Decision: implement only these fixes now

Make each change a separate commit against the current known-good baseline, so `git diff` remains the recovery path.

### Fix A: bound all argument reads (addresses 3.1)

1. **Table path.** Replace the `char token[MAXTOKEN]` reads in the set branches with an allocation-based read. Add a private helper (for example `readToken(char **val)`) that does `tokenLength`, `ca->allocate`, `getToken`, and nothing more. It must not copy `getValue(char**)`'s extra trailing-delimiter consume, so the table path's token consumption stays exactly what it is today. The helper NAKs on allocation failure and every return path frees the buffer.
2. **`CMDstr`.** Preserve the existing implicit length limit: reject any argument of `MAXTOKEN` or more characters (NAK). Without this, removing the 20-byte buffer would turn the token overflow into an overflow of the *destination* buffer, which has no size field. Longer strings need a new table field and are out of scope.
3. **`listCommand`.** Read with `getToken(CP->cmd, DELIM, MAXTOKEN)`. Any residue left on the line is already discarded by `clearLine()` at the end of `processCommands()`.
4. **`getValue(char**)` and the new helper.** If `ca->allocate()` returns NULL, call `ca->defrag()` and retry once.

### Fix B: check `sscanf` results (addresses 3.2)

In `getValue(int*)` and `getValue(uint32_t*)`, require `sscanf(...) == 1`. On failure, free the token and return false, so the caller sends a NAK. No other parsing behavior changes. Leave `getValue(float*)` alone for now, since changing it would alter accepted input for existing callers.

### Behavior changes to note in the update checklist

- Numeric set arguments of 20 or more characters used to corrupt the stack and are now parsed normally.
- `CMDstr` set arguments of 20 or more characters are now rejected with a NAK instead of overflowing.
- Non-numeric `int`/`uint32_t` arguments now produce a NAK instead of an undefined value.

Suggested release: patch bump to 1.1.1, with a line in `GAACE_Update_Checklist.docx` for the three items above.

## 5. Verification

Confirm first whether `test/test_commandProcessor` runs native or on target. Either way, add these regression tests *before* the fixes so they demonstrably fail on the baseline:

| Test | Expected after fix |
|---|---|
| Set a `CMDint`, `CMDfloat` and `CMDbyte` variable with a 25-character argument | No corruption of adjacent memory; value parsed or NAK as appropriate |
| `HELP,<25 characters>` | No corruption of `echo`/`mute`/`caseSensitive`/`numArgs` |
| `CMDstr` set with 19 characters, then 20 characters | 19 accepted, 20 NAK |
| `getValue(int*)` and `getValue(uint32_t*)` with a non-numeric token | Returns false |
| Several differently sized `getValue(char**)` calls in one line, sized to fail first-fit without coalescing | Allocation succeeds after the `defrag()` retry |
| Characterization test for the double-delimiter behavior in 3.4 | Documents current behavior; must not change in this work |

Recommended: record `micros()` per command through `processCommands()` before and after Fix A, since it changes the table path. No measurements exist yet, and any performance figure for this feature is an estimate until measured.

## 6. Deferred: value expressions (not scheduled)

### 6.1 The idea

A new `commandProcessor::getSetValue(&v, current, min, max)` that reads the next argument, accepts a plain number, `+=n`, `-=n`, or a conditional, range-checks the result, and returns one of: error, new value, or no change. Handlers pass the current value and limits instead of hand-rolling parse logic. With a compile-time flag, the table-driven `CMDint`/`CMDfloat`/`CMDbyte`/`CMDdouble` set commands would call the same function with `*pointer` as the current value, so registered variables get it with no handler code. A sketch of use:

```cpp
switch (cp.getSetValue(&v, TWvoltage[ch], minTWV[ch], maxTWV[ch]))
{
    case SET_ERR:      cp.sendNAK(); return;
    case SET_NOCHANGE: cp.sendACK(); return;   // a conditional ran a command instead
    case SET_VALUE:    TWvoltage[ch] = v; writeDAC(ch, v); cp.sendACK(); return;
}
```

A separate method name is proposed rather than another `getValue` overload, because a `float current` parameter would be ambiguous against the existing overloads.

### 6.2 Recommendation by piece

| Piece | Recommendation |
|---|---|
| The two bug fixes | Do now (section 4) |
| Value-only expressions (`+=`, `-=`, conditionals yielding a value) | Probably worth doing later, opt-in via `#define`, after a timing baseline exists |
| Command actions inside a set value | Defer until a second product needs it |

Reasons to defer command actions:

- It turns a data field into a small scripting language with its own rules (`_` substituted for commas, no `;`, depth limits, loop potential).
- It carries nearly all of the risk. `executeLine()` cannot be called from inside a handler: it saves only `rb`/`serial`/`mute`, then calls `processCommands()`, which ends with `ca->clear()`. That resets the allocator to one free block at offset 0, so the nested command's allocations would overwrite the outer command's live token text, and a later `free()` on a stale pointer would read a bogus header from the middle of that data. It also overwrites `cmd`, `numArgs` and `error`. The action therefore has to be copied into a processor-owned pending buffer and run after the outer command completes, with a recursion depth guard.
- On HV and instrument hardware, command strings that trigger other command strings are harder to reason about and test. Limits would still apply to the final value.
- GAACE_Script already provides autonomous behavior. A second mechanism in the parser would have to be maintained alongside it.
- As far as this review could see, MFT is the only product that needs it, but the other repositories were not reviewed.

### 6.3 Performance expectations (estimates, not measurements)

- Plain numbers: roughly neutral, possibly slightly faster than `String::toFloat()`.
- Relative and conditional values: a few compares and one add.
- Command actions: the real cost. Each `executeLine()` call allocates a `ringBuffer` and runs a second `findCommand()`. The risk is trigger-driven firing at kHz rates, where it could take a meaningful share of the main loop, and heap churn on small parts like SAMD21.
- Footprint: the parser would likely be a few hundred bytes to a couple of KB of flash, and RAM for the pending buffer (queue size times line length) only when the command-action option is enabled.

### 6.4 Open decisions if this is revisited

1. **Clamp vs reject.** Core currently rejects out-of-range values with a NAK; MFT clamps. A reasonable split is to reject out-of-range absolute values and clamp relative or conditional results, always enforcing the range after the expression resolves.
2. **Numeric precision.** `uint32_t` values above 2^24 lose precision if parsed through `float`. Restrict expressions to int/float/byte, or give `uint32_t` an integer-only path.
3. **Parser dependencies.** Keep the parser free of Arduino dependencies, using `strtof` with end-pointer validation, so it can be unit-tested on the host.
4. **MFT migration.** MFT uses its own `Serial.cpp` dispatcher, per its README, so it cannot call a Core `getSetValue` until it is moved onto `commandProcessor`. That is a separate project.

### 6.5 Documentation note

If this is ever built, the user-facing rules must be documented alongside it: `_` replaces commas inside actions, `;` cannot appear in any argument, and command actions run after the outer command's ACK with their replies discarded.
