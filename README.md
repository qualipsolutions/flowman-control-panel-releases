# Flowman Control Panel for Mac

Follow your local Codex and Claude Code sessions in one window. See what is running in Orbit, group projects by organisation, and open transcripts to review completed work.

[Explore Flowman](https://flowman-panel.qualipsolutions.co.za) · [Download the latest build](https://github.com/qualipsolutions/flowman-control-panel-releases/releases/latest)

## Install the test build

Use macOS 14 or newer on Apple silicon or Intel. Start at least one local Codex or Claude Code session. Either provider works independently. Regular ChatGPT and Claude chats are not included.

**This is an ad-hoc signed test build. It is not signed with an Apple Developer ID or notarized by Apple.** macOS may block the download from opening. Read [Apple’s guidance](https://support.apple.com/en-us/102445) and only proceed if you trust the source.

1. Download the universal DMG and its matching `.sha256` file from the same release.
2. In Terminal, change to the download folder and run `shasum -a 256 -c <checksum-file>`, substituting the downloaded checksum filename. Stop if the check fails.
3. Mount the DMG and drag Flowman Control Panel to Applications. Open it and select a project. New sessions refresh automatically.

In version 0.1.0, quit Flowman and replace the app in Applications with a newer build from GitHub Releases. Starting with 0.1.1, click the version in the bottom-right corner or choose Check for Updates from the app menu. Flowman checks GitHub at launch and every 12 hours. You choose when to install and restart.

## What to expect

Flowman reads local histories in the formats used by Codex and Claude Code. Older or newer storage formats may differ. Reading transcripts does not require a separate account. Sending prompts needs a compatible Codex executable or a connected Claude Code bridge. The optional bridge and mobile apps are not in this package.

The API listens on the Mac's loopback interface by default. Treat its access token as sensitive. You can turn the API off in the toolbar. Webhooks, paired devices and speech may send data outside the Mac when configured.

This repository hosts release notes, installers and checksums. Please report issues with your macOS version, processor, app version and steps to reproduce. Never post private session content, credentials, local paths or pairing codes.
