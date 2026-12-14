# sendMuseCuts

sendMuseCuts is the return path (iPhone → Muse) of MuseCuts, the two-way integration between Muse and iPhone Shortcuts. An iPhone recipe runs a Google Apps Script (GAS) web app, which writes data to Google Drive, and a Drive-connected Muse receives and reads it.

![Two-way integration overview](musecuts-en.png)

## Plans

- Japanese: [sendMuseCuts-plan.md](sendMuseCuts-plan.md)
- English: [sendMuseCuts-plan.en.md](sendMuseCuts-plan.en.md)

For the outbound path (Muse → iPhone), see the MuseCuts plan:

- Japanese: https://github.com/thetheorier/musecuts/blob/main/MuseCuts-1-0.md
- English: https://github.com/thetheorier/musecuts/blob/main/MuseCuts-plan.md

## How to use

Give the plan URL to your own Muse and ask it to explain and implement it with you. The plan covers four pillars: how to send from iPhone to Muse, what GAS code to build, what iPhone Shortcut recipe to make, and what Muse should do when it detects a new or updated file in Google Drive. A sample GAS implementation (with secrets masked) is included at the end of the plan as a coding reference; rebuild the mechanism itself to match your intended use cases.

Requires iOS 27 / iPadOS 27 or later for the notification automation side, and a Google account with Drive connected to Muse.
