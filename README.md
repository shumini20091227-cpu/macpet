
# MacPet

A desktop pet application available for macOS and natively adapted for Windows, featuring transparent floating windows, animated GIF expressions, power-saving playback, and expression management.

## Two Editions, Choose What Suits You

- **Classic Companion Edition 1.2.2**: Designed for quiet desktop companionship. Available for both macOS and Windows, with existing downloads retained.
- **Interactive Edition 2.0 Beta (Currently Mac Only)**: Designed for keyboard interaction. Select any expression under "Keyboard Interaction" in the right-click menu. The pet temporarily switches expressions while you type and returns to its previous expression **0.5 seconds** after you stop typing. This is a parallel spin-off edition and does not replace the Classic Edition.

[Download Mac Interactive Edition](https://github.com/shumini20091227-cpu/macpet/releases/tag/interactive-v2.0.0-beta.2) · [Interactive Edition Documentation](Interactive/README-互动版.md)

The Interactive Edition uses a separate application identity and data directory, allowing it to coexist with the Classic Edition. It includes the same 9 built-in GIF expressions, but additional expressions must be imported separately.

Enabling keyboard interaction for the first time requires macOS "Input Monitoring" permission. The application only detects keyboard activity and does not record input content. macOS Secure Input may temporarily suspend keyboard interaction.

Interactive Edition Beta 2 fixes an issue where keyboard monitoring failed to resume automatically after permission was granted and introduces monitoring status indicators. If keyboard interaction still does not work after upgrading, remove the old entry from Input Monitoring, add the current application again, and restart it. New versions with temporary signatures may not inherit previously granted permissions.

## Windows Edition

The Windows adaptation retains all existing features of macOS v1.2.2, sharing the same 9 expressions and parrot application icon. The macOS edition remains unchanged.

Download: [Windows Release](https://github.com/shumini20091227-cpu/macpet/releases/tag/windows-v1.2.2). Choose x64 (for standard Intel/AMD computers) or ARM64, fully extract the archive, and double-click `MacPet.exe`. No additional runtime installation is required.

After hiding the pet, double-click the parrot icon in the system tray to restore it. For detailed instructions and verification coverage, see [Windows/README.md](Windows/README.md).

## macOS Download and Installation

Download the latest `MacPet-1.2.2-universal.zip` from [GitHub Releases](https://github.com/shumini20091227-cpu/macpet/releases).

1. Extract the ZIP archive.
2. Drag `MacPet.app` into the Applications folder.
3. Double-click to launch. Requires macOS 14 or later and supports both Apple Silicon and Intel Macs. No installation of Swift or Xcode is required.

This version is not signed with a Developer ID or notarized by Apple, so Gatekeeper may block it on the first launch. Verify the download source before proceeding. macOS may provide an "Open" option in the right-click menu, or you may need to allow the application under "System Settings → Privacy & Security". Whether the application can launch directly depends on your system security settings. Do not disable system-wide security protections.

Before upgrading, quit the previous version and replace the application. Imported expressions, deletion states, and preferences are stored locally. Existing expressions with the same ID will not be overwritten.

## v1.2.2

Introduces a new transparent parrot application icon, displayed in Finder, the Dock, and the installed application.

Removes the focus timer, Pomodoro rewards, feeding functionality, and their associated menus, animations, and notifications. The application now focuses on desktop companionship and animated expressions.

- Includes all 9 GIF expressions from this release, automatically added to the expression list on the first launch.
- Right-click and select "Switch Expression" to choose an expression. Supports importing multiple GIF / PNG files at once.
- Click the "×" next to an expression to delete it. "Batch Delete..." supports multiple selections, Select All, Deselect All, and selection counts.
- Animations play at half speed by default. Select 0.25× / 0.5× / 0.75× / 1× under "Animation Speed" in the right-click menu.
- Preserves GIF transparency and original frame sequences. Playback speed and expression selections persist across application restarts.
- Fixes an issue where the macOS "Reduce Motion" setting caused GIF animations to freeze.

See [CHANGELOG.md](CHANGELOG.md) for the complete changelog and [v1.2.2](docs/releases/v1.2.2.md) for release notes.

## Usage

- Drag the pet: Move it around the desktop.
- Single-click: Open the ChatGPT website.
- Right-click: Switch, import, or delete expressions; adjust animation speed and size; hide or quit the application.
- Animated expressions do not apply the original character's highlight effects or breathing animations. You can switch back to the "Original Character" at any time.

"Power Saving Mode (Recommended)" is enabled by default in the right-click menu. Animation updates are limited to 12 times per second, or 6 times per second when the system is in Low Power Mode. Disabling Power Saving Mode restores a maximum of 30 updates per second.

The application schedules one-shot timers based on the timing of the next GIF frame, avoids redundant refreshes of identical frames, and does not rebuild the root view for every frame. Static PNG expressions do not activate animation timers.

Frame updates are suspended when the pet is hidden or fully occluded, or when the screen is locked or asleep.

Import limits: a maximum of 1,000 frames, a maximum resolution of 4096×4096 per frame, and a total decoded RGBA memory limit of 256 MB.

## Built-in Expressions

- 10W_PNGTuber 加载中_2026-10-13-08-59-36
- 10W_记录 1_2026-10-13-08-58-56
- 10W_PNGTuber 闲置_2026-10-13-08-59-29
- 10W_驾驶_2026-10-13-08-53-38
- 10W_TrashTuber 闲置_2026-10-13-09-04-06
- 10W_PNGTuber 说话_2026-10-13-08-59-39
- 10W_礼物 2_2026-10-13-08-55-29
- 10W_加载(睡觉)_2026-10-13-08-57-19
- 10W_主意_2026-10-13-08-56-11

Expressions are copied to `~/Library/Application Support/MacPet/Expressions/`. Deleting an expression only moves the application-managed copy to the Trash and does not affect the original imported file. Once built-in expressions have been added for the first time, expressions deleted by the user will not be automatically restored upon restart. The original character remains available as a fallback.

Release packages contain only the application and expression assets, excluding the author's window positions and personal preferences.

## Build from Source

Requires macOS 14+, Swift 6, and Command Line Tools.

```bash
cd MacPet
./scripts/test.sh
./scripts/make_app.sh
```

Build the universal version and generate a ZIP archive:

```bash
./scripts/package_release.sh
```

If the default Swift 6.4 build engine encounters module cache errors, pass `--build-system native`, for example, `./scripts/make_app.sh --build-system native`. This option serves as a compatibility workaround for the current toolchain.

Release package verification: `MacPet.app/Contents/MacOS/MacPet --verify-release`. Verification uses isolated temporary directories and preferences without modifying existing expressions.

## License and Attribution

For personal, non-commercial use only. Commercial use is prohibited. See [LICENSE](LICENSE) for details.

The original character is adapted from the chibi character design of Bilibili content creator [初风y不行](https://space.bilibili.com/651923923/). All other built-in characters and their expressions are provided by Bilibili content creator 午夜Mid是150w的鹦鹉 (myself). Attribution must be retained in any public use.

Additional animations are provided by the project maintainer. The project license does not grant any additional commercial usage rights to third-party characters or assets.
