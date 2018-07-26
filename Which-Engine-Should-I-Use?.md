Each engine has its own advantages and disadvantages, so pick the one that works best for you.

|                                                         | [Juli](https://juli.getwebcatalog.com) | [Google Chrome](https://chrome.com) | [Chromium](https://www.chromium.org) | [Mozilla Firefox](https://firefox.com) |
| ------------------------------------------------------- | -------------------------------------- | ----------------------------------- | ------------------------------------ | -------------------------------------- |
| Supported platforms                                     | macOS | Windows | Linux                | macOS | Windows | Linux             | macOS | Linux                        | macOS | Windows | Linux                |
| Browser engine                                          | Electron/Blink                         | Blink                               | Blink                                | Gecko                                  |
| Notifications	                                          | x                                      | x                                   | x                                    | x                                      |
| Dock badge		                                      | x                                      |                                     |                                      |                                        |
| Tabs	                                                  |                                        |                                     |                                      | x                                      |
| Dark mode		                                          | x                                      |                                     |                                      |                                        |
| Easy-to-use customization                               | x                                      |                                     |                                      |                                        |
| CSS/JS injection	                                      | x                                      |                                     |                                      |                                        |
| Custom user-agent		                                  | x                                      |                                     |                                      |                                        |
| [WebExtensions](https://wiki.mozilla.org/WebExtensions) |                                        | x                                   | x                                    | x                                      |

### Known Bugs
- Google Chrome & Chromium
  - Linux: High-res icon is displayed in launcher. However, Chrome will override Taskbar icon with the page icon upon load. This lowers your Taskbar icon resolution [#9](https://github.com/webcatalog/webcatalog/issues/9).
  - macOS: Dock icon launches Chrome instead of the app if all windows are closed [#8](https://github.com/webcatalog/webcatalog/issues/8).
- Firefox
  - Firefox doesn't have a special mode for standalone apps so you'll need to manually hide UI elements in your application's profile to make using your 'web app' more pleasant [#7](https://github.com/webcatalog/webcatalog/issues/7).