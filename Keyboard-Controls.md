# Keyboard Controls
## Legend
| Action                                    | Hotkey (< 1.7.0)   | Hotkey (>= 1.7.0) |
| ----------------------------------------- | ------------------- | ----------------- |
| Play / Pause Timer                        | `Spacebar`          | No changes        |
| Restart Timer                             | `R`                 | No changes        |
| Restart Application                       | N/A                 | `F5`              | 
| Switch Timer Mode (Work / Break)          | `Q` / `Ctrl + R`    | No changes        |
| Switch Theme (Light / Dark)               | `1` / `Numpad 1`    | `T` / `Ctrl + U`  |
| Switch Digit Layout to Full               | `F1`                | `Ctrl + F1`       |
| Switch Digit Layout to Detail             | `F2`                | `Ctrl + F2`       |
| Switch Digit Layout to Standard (Default) | `F3`                | `Ctrl + F3`       |
| Switch Digit Layout to Simple             | `F4`                | `Ctrl + F4`       |
| Switch Digit Layout to Bare               | `F5`                | `Ctrl + F5`       |
| Select All Digits                         | `Ctrl + A`          | No changes        |
| Copy                                      | `Ctrl + C`          | No changes        |
| Paste                                     | `Ctrl + V`          | No changes        |
| Cycle Through Digits                      | `Tab`               | No changes        |
| Select Next Digit                         | `Right Arrow`       | No changes        |
| Select Previous Digit                     | `Left Arrow`        | No changes        |
| Deselect Digit                            | `Escape`            | No changes        |
| Increment Digit                           | `Up Arrow`          | No changes        |
| Decrement Digit                           | `Down Arrow`        | No changes        |
| Delete / Clear Digit                      | `Delete` / `Return` | No changes        |

## Changelog
Keyboard support was initially introduced in Version 1.1.0

### v1.7.0
- Hotkeys have been rearranged to more appropriate keys (PR #41)
	- Fixes #37
- Introduced new action `Restart Application`. 
	- Note: This will wipe all settings to their factory defaults.
	- Confirmation dialogs invoked from the main class now have an "interruptible" parameter that can be utilized.

### v1.3.0
- Added hotkeys for switching digit layouts (PR #13)

### v1.2.0
- Added Alternative/Secondary Switch Timer Mode Hotkey (`Q`) (3d27bbbad52b99ecbfdd3b5dcf8fc82cf9ac7fd9)

### v1.1.0
- Added Play / Pause Timer Hotkey (01216c42ac41e6a82d6cdb2e1c48f05405ebd390 & 2cb4035e53fd2036ad75e59c01e6a078e7e41738 & 8bad142c896e4129e46bd304b7982e08c0f800b9)
- Added Restart Timer Hotkey (408e02fe1acdee1a06194d4efb3cdc3a21f19e2b)
- Added Switch Timer Mode Hotkey (408e02fe1acdee1a06194d4efb3cdc3a21f19e2b)
- Added Select All Hotkey (01216c42ac41e6a82d6cdb2e1c48f05405ebd390)
- Added Copy & Paste Functionality (01216c42ac41e6a82d6cdb2e1c48f05405ebd390)
- Added Digit Cycling (01216c42ac41e6a82d6cdb2e1c48f05405ebd390 & 9fbc5e05545e4f730abc016df5c3e77e7ee2e3e7)
- Added Deselect Hotkey (01216c42ac41e6a82d6cdb2e1c48f05405ebd390)
- Added Delete / Clear Digit Hotkey (01216c42ac41e6a82d6cdb2e1c48f05405ebd390 & 678bf299c663f7583413962befde8660f7216064)