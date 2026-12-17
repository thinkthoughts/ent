# RLT-ENT-001 — Pre-meeting baseline
Status: PENDING EXECUTION. Intake 2026-12-17. Upstream qizwiz/ent at 6f36de4327f8aa325f3e5101b89cec4916bbd2f8.
## Reproduction
Fresh disposable clone at the pin above; review source, record SBCL version and exit status. From repository root:
```sh
sbcl --version
(cd tests && sbcl --script test-core.lisp)
```
The test loads ../src/core.lisp relative to working directory. Three upstream assertions cover symbol-valued insert, delete and update. Inspect any additional tests and dependencies at the pin.
## Follow-on checks
Test separately allocated equal strings, duplicate values, missing targets, root deletion, and shared node references. Source uses EQ; determine intended identity semantics before classifying any discrepancy as a bug. Record input, expected behavior (explicit assumption where necessary), output and independent replay. No source change or upstream submission.
Meeting goal: ask Jonathan which direction matters to him.