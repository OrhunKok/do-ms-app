# DO-MS for macOS

The DO-MS app for Macs with Apple silicon, running macOS 14 or newer. DO-MS draws
the QC plots that answer whether an LC-MS/MS run is healthy, from a search's output
or from the raw files themselves.

## Installing it

1. Download **DO-MS-standalone-macOS.zip** from the
   [latest release](https://github.com/OrhunKok/do-ms-app/releases/latest) and open it.
2. Move **DO-MS.app** to your Applications folder.
3. The app is not notarized by Apple, and macOS refuses to open a downloaded app
   that is not. Open Terminal (Applications → Utilities → Terminal), paste this line
   and press return:

   ```
   xattr -dr com.apple.quarantine /Applications/DO-MS.app
   ```

   It tells macOS that the app came from somewhere you trust. Without it, the app
   starts and closes again at once, with no message.
4. Open DO-MS from Applications.

Every file is read on the Mac itself, and nothing is uploaded anywhere. Once the app
is in Applications it downloads each new release itself and asks before opening it.

This repository holds the releases alone, and no source code.
