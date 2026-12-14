# Esment Local

Esment is a personal, long-term memory that works across your AI assistants.
This plugin connects your assistant to the Esment app on your Mac, so it can
recall what you have shared before (your projects, preferences, decisions and
notes) before it answers, and save new facts as you share them. Your memories
stay on your Mac, and you can review, edit or delete any of them in the Esment
app at any time.

## What the plugin contains

- **The Esment Local connector**: starts the memory server that comes with the
  Esment app, on your own computer.
- **The recall skill**: tells the assistant when to read your memory and when
  to save to it, and how to correct or remove a stored fact.

## What it sends and where

The connector runs on your computer and keeps your memories on your disk. The
plugin itself sends nothing to any server: the assistant talks to the Esment
app on your Mac. If you turn on sync or a cloud model in the Esment app, the
app's own settings decide what leaves your Mac.

## Requirements

The Esment app for macOS, installed and opened once. Without the app, use the
Esment cloud plugin instead.

## Example prompts

- "What do you know about my current projects?"
- "Remember that I prefer short answers with code first."
- "Turn my latest voice note into memories."

## Support

Use the support link on the plugin's listing.

## License

MIT.
