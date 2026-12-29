# CueLock

CueLock listens to timecode (LTC) coming into your Mac's audio interface and sends MIDI messages at the times you choose. It was made for recalling snapshots in Waves SuperRack, and works with anything that takes MIDI.

**[Download the latest version](https://github.com/hershido/cuelock-releases/releases/latest)**

## Requirements

- A Mac with Apple silicon (M1 or newer)
- macOS 11 or later

## Install

1. Open the `.dmg` and drag CueLock into Applications.
2. The first time you open it, macOS warns that it can't verify the developer, because the app isn't signed with an Apple Developer ID.
   - **macOS 15 or newer:** close the warning, then go to System Settings > Privacy & Security and click **Open Anyway** next to CueLock.
   - **Older macOS:** right-click CueLock, then choose Open > Open.
3. Click Allow when asked for Microphone access. That is how macOS names listening to an audio input.

The setup guide is in `Quick Start.txt`, inside the `.dmg`.
