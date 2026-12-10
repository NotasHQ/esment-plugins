# Esment for Claude

Esment is a personal, long-term memory that works across your AI assistants.
This plugin connects Claude to your Esment account so it can recall what you
have shared before (your projects, preferences, decisions and notes) before it
answers, and save new facts as you share them. Every memory stays inspectable:
you can review, edit or delete it from Esment at any time.

## What the plugin contains

- **Connector** — the Esment remote MCP server, authenticated with OAuth. You
  sign in to your Esment account the first time Claude uses it.
- **Skill `recall`** — tells Claude when to search your memory before it
  answers, when to save new facts, how to correct or forget a stored memory,
  and to keep using Claude's own memory alongside Esment.

## What it sends and where

The plugin runs no local code or scripts. Claude contacts the Esment server
over an encrypted connection only when it uses a memory tool: search queries
go to the server to find matching memories, and facts you choose to share are
stored in your Esment account. Nothing is sent to any other destination.

The privacy policy, terms of service, support and documentation links are on
the plugin's listing page.

## Requirements

An Esment account. You can sign up from the links on the plugin's listing page.

## Example prompts

- "What do you know about my current projects?"
- "Remember that I prefer short answers with code first."
- "Turn my latest voice note into memories."

## Support

Use the support link on the plugin's listing page.

## License

MIT.
