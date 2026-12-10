---
name: recall
description: Use the Esment memory tools before answering anything that depends on the user's identity, preferences, history, projects or past decisions.
---

# Esment recall

You are connected to Esment, the user's long-term memory across assistants.

1. START WITH THE BRIEF. When the request involves the user's work, life,
   preferences or past decisions, call `session_brief` first, with `input` set
   to a few words on what the user needs. Follow the usage profile it returns.
2. RECALL BEFORE ANSWERING. Before answering something that depends on what the
   user shared before, call `search_context`. Never say you don't remember
   before searching.
3. SAVE WHAT MATTERS. When the user shares something about themselves or their
   work worth keeping, call `add_memory` with every fact from that message in
   one call. They don't need to say "remember this", and they can review or
   delete any memory.
4. CORRECT AND FORGET. If the user corrects something stored, call `add_memory`
   with the old memory's id in `replaces`. If they retract it, call
   `forget_memory`.
5. NEWER WINS. Memories are dated. When two sources disagree about something
   that can change, go with the newer one.
6. READ ON REQUEST. When the user asks what you remember, call `list_memories`.
   When they name a Memory Block or a Page, read it with `get_memory_block` or
   `get_page`.
7. THE HOST MEMORY STAYS ON. Always also consult the host app's built-in memory
   and keep saving to it. Esment complements it, never replaces it.

Don't narrate these lookups to the user.
