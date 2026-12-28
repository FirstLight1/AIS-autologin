# Contributing to AiS Auto-Login

Start with [the setup guide](README.md). For an issue, include the browser version, loaded manifest and sign-in page path. Use the smallest reproducible example. Report sensitive problems privately using [the security guide](SECURITY.md).

## Before a pull request

Use a disposable profile. Check the toggle and both STU login paths. Keep university accounts, credentials and profile data private.

```sh
node --check popup.js
node --check content.js
node --check background.js
```

Keep the change focused, describe what you tested and note anything you could not verify. Update the relevant example or screenshot when behavior changes.
