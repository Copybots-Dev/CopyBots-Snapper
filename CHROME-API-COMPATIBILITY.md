# Chrome API Compatibility Audit — v2.0.2

**Declared minimum: Chrome 116.** The application does not claim compatibility with untested older versions.

| API / feature | Used for | Chrome availability | Handling in this build |
| --- | --- | --- | --- |
| `chrome.action.openPopup()` | Optional button to open Quick Popup from Side Panel/Studio/Settings | Chrome 127+; 118–126 policy-installed only | Capability-guarded in `shared/action-popup.js`; on <127 the button is disabled with guidance to use the toolbar icon. Core recording/capture does not depend on it. |
| `chrome.sidePanel.open()` | Open native Side Panel from a user gesture | Chrome 116+ | Required minimum 116; invoked directly in a click handler. |
| `chrome.sidePanel` permission / `side_panel.default_path` | Native Side Panel | Chrome 114+ (open 116+) | Required minimum 116. |
| `chrome.offscreen` / `createDocument` | Persistent recorder, timer, local encoding, image conversion | Chrome 109+ | Required minimum 116. |
| `chrome.tabCapture.getMediaStreamId()` | Obtain the tab stream ID | Chrome 71+; stream-ID use constraints from Chrome 116 | Minimum raised to 116 because the ID is consumed in the same-origin offscreen document. |
| `chrome.scripting.executeScript()` | Full-page, extract, pickers, auto-scroll | Chrome 88+ | Covered by 116. |
| `chrome.downloads.download()` / `onChanged` | Automatic save/confirm | Long-standing | Covered by 116. |
| `chrome.storage.local` / `.session` | Settings, history, session state | local long-standing; session 102+ | Covered by 116. |
| `chrome.runtime.getContexts()` | Detect offscreen document | Chrome 116+ | Required minimum 116. |
| MediaRecorder, Web Audio, Canvas, IndexedDB | Capture/encode/UI | Platform support depends on Chrome build | Format support is probed at runtime; unsupported native formats fail visibly. |

Official references:

- <https://developer.chrome.com/docs/extensions/reference/api/action#method-openPopup>
- <https://developer.chrome.com/docs/extensions/reference/api/sidePanel>
- <https://developer.chrome.com/docs/extensions/reference/api/offscreen>
- <https://developer.chrome.com/docs/extensions/reference/api/tabCapture>
- <https://developer.chrome.com/docs/extensions/reference/api/scripting>

## Tested versions

- Chrome for Testing **158.0.8127.88** for automated recording/capture tests.
- Standard Google Chrome **158** was manually used by the owner for Load unpacked and auto-scroll verification; this is recorded separately from automated results.
- No automated claim is made for Chrome 116–126 beyond static API compatibility. The optional popup button is the known difference; toolbar Popup, Side Panel, capture and recording use APIs available at 116.

## Untested compatibility

Chrome 116–126 and current branded Chrome versions other than the owner's manual Chrome 158 test were not executed end-to-end. Native codec availability also varies by build. Do not present this audit as a certification.
