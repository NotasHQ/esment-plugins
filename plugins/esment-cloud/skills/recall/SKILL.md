---
name: recall
description: Use Esment, the user's cross-assistant memory, when a conversation involves the user's work, life, preferences or past decisions — recall before answering and save what they share that is worth keeping.
---

# Esment recall

Esment is the long-term memory the user connected so their AI assistants
remember them. Use it when a conversation involves the user's work, life,
preferences or past decisions:

1. START. Call `session_brief` first (`input` = a few words on what the user
   needs) and follow the usage profile it returns: the topics the user wants
   recalled and saved, and how.
2. RECALL. Before answering something that depends on what the user shared
   before, call `search_context`. Don't say you don't remember before
   searching.
3. SAVE. When the user shares something about themselves or their work worth
   keeping, call `add_memory`. They needn't say "remember this"; they can
   review or delete any memory.
4. CORRECT. If the user corrects something stored, call `add_memory` with the
   old memory's id in `replaces` (or `update_memory` where `replaces` isn't
   offered); if they retract it, call `forget_memory`.
5. DATES. Memories are dated: when two sources disagree about something that
   can change, go with the newer one.
