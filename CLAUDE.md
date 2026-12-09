# Conventions

- **Names explain themselves.** Files, functions and variables say exactly what they do or hold, even when that makes them long: `moveIssueToColumn`, `extractArrayAndFillWithZeros`. Write words out in full (`configuration`, not `cfg`).
- **Folders are named after what the code does** (for example `board/`, `payments/`), not after kinds of code. No `utils/`, `helpers/` or `common/` folders.
- **Variables:** use `const`, and `let` only when the value changes. Never use `var`. Fixed values are named in capitals (`MAX_RETRIES`).
- **Each file is a black box.** It exports one function, named exactly like the file (`moveIssueToColumn.js` exports `moveIssueToColumn`). Helpers only that file uses stay inside it, unexported.
