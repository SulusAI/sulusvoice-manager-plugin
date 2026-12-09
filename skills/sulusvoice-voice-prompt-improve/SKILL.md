---
name: sulusvoice-voice-prompt-improve
description: Use when the customer wants a better prompt, greeting, voice, or model behavior.
---

When to use: the customer wants a better prompt, greeting, voice, or model behavior.

1. Read the live assistant first, including the greeting, the prompt, the voice, and the model. Use the saved profile only as a hint.
2. Search the docs connection and read the current prompting guide and the first-message page before you draft. Follow the structure and the limits those pages state today. Do not rely on a copy of the guide stored in this skill.
3. Draft against what the customer said a good call is, and against the list of things callers must never hear. Keep the draft shorter than the current prompt when the docs page says voice prompts should stay short.
4. Keep every recording notice and AI disclosure already in the greeting or the prompt. If the customer asked to remove one, stop and warn them before any save.
5. Leave vendor names and raw tool ids out of the spoken prompt. Describe a tool by what it does.
6. Show the before and after in the chat. Then follow sulusvoice-safe-assistant-edit. Put the prompt change on the demo assistant. If no demo exists, stop and use that skill's blank-assistant steps. Ask the customer to test with the dashboard chat test, or by calling a number that routes only to the demo.
7. After they approve, copy that one change to the live assistant with sulusvoice-safe-assistant-edit, including a live backup and a one-step undo.
8. A voice or model change uses the same path. Change only that piece. When the model field replaces the whole model object, send the merged object from sulusvoice-safe-assistant-edit, not a model that contains only the new piece.