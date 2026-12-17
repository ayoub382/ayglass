**AyGlass – Adaptive Menu Bar for macOS**

AyGlass is a lightweight macOS utility that automatically matches the menu bar background to the color of your active application in full-screen mode, replacing the default black bar with a seamless, visually consistent appearance.
Features
- Adaptive colors — Automatically detects and matches the application's color scheme.
- Light and dark mode support — Adjusts menu bar icons and text for better readability.
- Full-screen only — Preserves the original macOS appearance outside full-screen mode.
- Gesture support — Designed to maintain individual application colors when switching between full-screen applications using three-finger trackpad gestures.
- Fast response — Updates colors at a target interval of 150 milliseconds.
- Privacy-friendly — Processes screen colors locally without storing screenshots or transmitting data.
- Universal compatibility — Built for both Apple Silicon and Intel Macs running macOS 14 or later.
  <img width="2304" height="1116" alt="image" src="https://github.com/user-attachments/assets/dc8aed4b-5166-4aa6-97b4-f51c5c6cbcb1" />
  
its workin for all apps , not only chrome !

**How it works**
AyGlass uses Apple's ScreenCaptureKit to analyze a small area beneath the menu bar, determine its dominant background color, and dynamically apply a matching overlay. Each full-screen workspace can maintain its own independent color.
Requirements
- macOS Sonoma 14.0 or later
- Screen Recording permission
- Apple Silicon or Intel processor

**System Requirements**
AyGlass is designed exclusively for macOS. It does not currently support iOS or iPadOS.
Requirement	Minimum
Operating System	macOS 14.0 Sonoma or later
Processor	Apple Silicon (M1 or newer) or Intel 64-bit
Permissions	Screen Recording
Internet connection	Not required after installation
External dependencies	None


**Installation**
1. Download ayglass.dmg from the GitHub repository.
2. Double-click the downloaded DMG file.
3. Drag TeinteDuo.app into the Applications folder.
4. Eject the mounted disk image.
5. Open TeinteDuo from your Applications folder.
6. Grant Screen Recording permission under System Settings →accessibilty → Privacy & Security → Screen & System Audio Recording.
7. Click Quit & Reopen if prompted.
8. Enter full-screen mode in any application and enjoy the adaptive menu bar.
   
**How to Use**
- Enter full-screen mode using the green window button.
- AyGlass automatically detects the application's background color.
- Switch between full-screen applications using three-finger trackpad gestures.
- Exit full-screen mode to restore the default macOS menu bar.
- Reopen the application to pause, resume, or quit AyGlass.

**Important Notes**
- TeinteDuo is the recommended version included in the DMG.
- Run only one version at a time to prevent overlapping menu bars.
- AyGlass is locally signed but not yet notarized by Apple. macOS may display a security warning.
- Compatibility with every macOS version and hardware configuration has not been fully tested.
- All color processing happens locally. No screenshots are saved or uploaded.
  
**Uninstallation**
1. Quit AyGlass.
2. Move the application from the Applications folder to the Trash.
3. Remove its Screen Recording permission from System Settings.
