# Talk Share releases

Downloads for **Talk Share by Incrementic**, a Mac app that checks the health of a conversation: who held the floor, who barely got in, judged against the kind of conversation it was. Everything runs on your Mac.

- Website: https://talkshare.incrementic.com
- Latest download: [Releases](https://github.com/incrhst/talkshare-releases/releases/latest)

Requires a Mac with Apple Silicon and macOS 14 or later.

**First launch.** Early access builds aren't notarised yet. macOS will block the app the first time: open System Settings › Privacy & Security and click **Open Anyway**. After that, Talk Share updates itself.

**Updates are signed.** Each zip is signed with an Ed25519 key held by Incrementic. Talk Share checks the signature against the public key built into the app before installing anything. The SHA-256 of each zip is in its release notes.

This repository holds release files only. The source is private.
