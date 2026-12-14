# DO-MS for macOS

The DO-MS app for Macs with Apple silicon, running macOS 14 or newer. DO-MS draws
the QC plots that answer whether an LC-MS/MS run is healthy, from a search's output
or from the raw files themselves.

Download **DO-MS-standalone-macOS.zip** from the
[latest release](https://github.com/OrhunKok/do-ms-app/releases/latest), open it,
and move DO-MS.app to Applications. The app is not signed with an Apple Developer
ID, so the first time macOS says that it cannot check it: open System Settings →
Privacy & Security, choose **Open Anyway** beside the message about DO-MS, and open
the app again.

Every file is read on the Mac itself, and nothing is uploaded anywhere. Once the app
is in Applications it downloads each new release itself and asks before opening it.

This repository holds the releases alone, and no source code.
