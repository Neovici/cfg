---
'@neovici/cfg': patch
---

fix(web): remove obsolete firefox concurrency 1 workaround

The firefox launcher no longer forces `concurrency: 1`. It was a temporary
fix for firefox 135 unable to run tests in the same file in parallel
(modernweb-dev/web#2907), fixed upstream in playwright 1.52. Firefox now
follows the global test runner concurrency like chromium does.
