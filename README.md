# DO-MS

DO-MS draws the QC plots that answer whether an LC-MS/MS run is healthy, from a
search's output or from the raw files themselves. It runs on the computer you install
it on: every file is read there, and nothing is uploaded anywhere.

## Installing it

Download the file for your computer from the
[latest release](https://github.com/OrhunKok/do-ms-app/releases/latest):

| Your computer | File |
|---|---|
| Mac with Apple silicon (M1 and newer) | `DO-MS-standalone-macOS-arm64.zip` |
| Mac with an Intel processor | `DO-MS-standalone-macOS-x86_64.zip` |
| Windows | `DO-MS-standalone-Windows-AMD64.zip` |
| Linux | `DO-MS-standalone-Linux-x86_64.zip` |

The Apple menu's About This Mac says which Mac you have. The Mac builds need macOS 14
or newer.

### On a Mac

1. Open the zip and move **DO-MS.app** to your Applications folder.
2. macOS refuses to open a downloaded app that Apple has not notarized, and this one
   is not: it starts and closes again at once, with nothing said. Open Terminal
   (Applications → Utilities → Terminal), paste this line and press return:

   ```
   xattr -dr com.apple.quarantine /Applications/DO-MS.app
   ```

3. Open DO-MS from Applications. It opens in a window of its own.

### On Windows and Linux

1. Unpack the zip wherever you keep programs.
2. Run **DO-MS** inside the folder (`DO-MS.exe` on Windows). Windows warns that the
   program is from an unknown publisher: choose **More info**, then **Run anyway**.
3. DO-MS opens in your browser. The console window it opens says where DO-MS is;
   leave it open while you use DO-MS, and close it to stop DO-MS.

## Keeping it up to date

Once it is installed where you can write to it, DO-MS downloads each new release
itself. On a Mac it asks before opening the new version; on Windows and Linux the new
version opens the next time you start DO-MS. An app still inside the download folder
on a Mac is run by macOS from a read-only copy of itself and cannot replace itself,
which is why it should be moved to Applications first.

This repository holds the releases alone, and no source code.
