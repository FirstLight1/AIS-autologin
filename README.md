# AiS Auto-Login

Fill and submit the STU Bratislava sign-in form from a browser profile you control. Use the popup to save credentials or pause automatic sign-in.

[Chrome setup](#installation) · [Firefox setup](#installation) · [Privacy](docs/privacy-policy.md) · [Source](content.js)

![AiS popup with username, password and automatic sign-in toggle](docs/images/popup.png)

## Installation

| Browser | Load a development copy |
| --- | --- |
| Chrome | In a separate copy of the folder, copy `manifest.chrome.json` over `manifest.json`. Open `chrome://extensions`, enable Developer mode and choose **Load unpacked**. Select that copy. |
| Firefox 142+ | The root `manifest.json` includes Gecko settings. On `about:debugging#/runtime/this-firefox` choose **Load Temporary Add-on** and select that file. Reload after restarting Firefox. |

1. Open the extension popup in your own browser profile. Enter your AiS username and password and choose **Save credentials**.
2. Enable automatic sign-in and visit [the STU sign-in page](https://is.stuba.sk/auth/). Check the address before entering any credentials. Complete any additional verification the site requires.
3. To pause, switch off auto-login. To replace the saved login, save a new pair. To remove the extension's local data, uninstall it from the browser’s extensions manager. Disabling alone retains the saved values.

## Permissions and limits

| Permission | Reason |
| --- | --- |
| `storage` | Keep the username, encrypted password and toggle in the local browser profile. |
| `activeTab` | Refresh the active page after a toggle change. |
| Site access | Run the form handler on matching pages at `idp.stuba.sk` and `is.stuba.sk/auth/*`. |

The [popup](popup.js) encrypts the password using Web Crypto. The username and supporting data remain in the same profile so the [page script](content.js) can fill the form automatically. Anyone who controls that profile may be able to sign in. Avoid shared or untrusted profiles. Changing a password on the site does not update the stored copy.

## Development checks

Load a temporary profile. Confirm the empty popup displays correctly, the switch survives closing the popup and the disabled state leaves the form alone. Use a test account for sign-in and redact screenshots before reporting an issue.

[MIT license](LICENSE) · [Support the project](https://ko-fi.com/firstlight)
