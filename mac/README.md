# Outfit Tree for Mac

Version 2.22 · 30 December 2026

## What the Mac edition adds

- **Alfred.** A Claude chat inside the app that gives his opinion on the outfit you have on. He speaks with a British voice, and you can pick another voice in his options. You can talk to him with the microphone button, or hands-free. He can also read one Vinted results page when you ask.
- **Try-on pictures.** Pictures of me in the pieces I am trying on (the camel overcoat and the burgundy rollneck), shown in Wardrobe while I try them.
- Everything else is the same as the web edition.

## What you need

- A Mac.
- For Alfred: the Claude desktop app (or Claude Code) installed and signed in. Alfred uses it on your Mac. There is no API key in the app.

## Install

1. Download the newest `Outfit-Tree-Mac` zip from Releases and unzip it. The 2.22 download is offline until a new build is ready; 2.12 is there for now.
2. Move `Outfit Tree.app` to Applications.
3. The app is not notarised by Apple, so macOS blocks it the first time. Run this in Terminal, then open it:

   `xattr -dr com.apple.quarantine "/Applications/Outfit Tree.app"`

## Good to know

Alfred speaks with Kokoro, an open voice that runs on your Mac. That is most of the download size.
