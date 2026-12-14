# Weak spots to revisit

Named misconceptions, split out of `state/PROGRESS.md` so session start stays cheap. Read only at
the session-opener warm-up, in a `review` session, and at close — never at session start.

**Line format** (new entries; older ones without `Held` count as `0/2`):
`- **<misconception label>** (topic, date). Why it is wrong. Re-test: <framing>. Held: n/2`
Each lesson's warm-up re-tests one entry; two holds in a row closes it.

- **"Java copies the reference, not the value"** (01, 2026-11-22). The reference IS the value: Java copies the value in the variable, and for an object that value is a reference, so what is not copied is the object. Re-test: "When you pass an object to a method, what exactly is copied and what is not?" Held: 1/2
- **Cannot name the dangers of autoboxing** (01, 2026-12-14). Knew add boxes and get unboxes, but under interview framing gave no danger: `==` on wrappers compares references (false above 127), and unboxing `null` throws NPE. Re-test: "Where can autoboxing blow up in production? Give two cases." Held: 0/2
- **Answers arrive without the reason** (cross-topic, 2026-12-14). Gives the verdict ("not purely", "9,9") and stops; interviewers grade the why. Re-test: any question; the verdict counts only with its reason. Held: 0/2
