---
'@aws-amplify/cli-core': patch
---

Fix `Printer.clearConsole` so it respects the configured stdout stream and gracefully handles terminals without cursor control support.
