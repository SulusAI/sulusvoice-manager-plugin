---
name: sulusvoice-safe-assistant-edit
description: Use before any save to an assistant, a squad, a tool, or a knowledge document.
---

When to use: before any save to an assistant, a squad, a tool, or a knowledge document.

1. Load the write tool and read its parameter text before every write. Trust that text for whether a field patches one value or replaces a whole object. When the description says the model object, the squad member list, or the stored tool config replaces the whole value, use the merge steps below. When it says a field is partial, send only that field. Re-read the description every time, because it can change.
2. Decide if the target is live. List phone numbers and published squads. A live target is an assistant a number routes to, a squad a number routes to, or a tool already attached to one of those. Anything you are not sure about is live.
3. Live edits go to the demo first. The demo is the assistant this customer named for that live assistant and stored in memory. If none is stored, ask which assistant is the demo. Nobody can copy an assistant, including the dashboard and the API. Ignore a docs page that describes a clone. Ask them to create a blank assistant by hand, then find it with list-sulus-assistants. You may show the live settings for them to copy. Once that blank assistant exists, you may write the live settings into it with update calls, each with a before and after and a card. Stop live edits until a demo exists, or they accept a live edit in this conversation. Squads are the exception: duplicate-squad copies a squad into a draft.
4. During the no-change hours in memory, do not write to a live target. A demo with no number attached can still be edited. Say that is what you are doing.
5. Read the full current record. For an assistant, get the assistant. For a squad, get the squad. For a tool, get the tool. For a document, get the document.
6. Build the next value by copying the current record and changing only the piece the customer asked for. When the field replaces a whole object, the copy must include every nested value you are not changing, including messages and tool ids inside a model, and every squad member you are not changing.
7. Show the customer a short before and after in the chat: the field name in plain words, the current value, and the new value. For a prompt or greeting, quote the changed paragraphs, not the whole file, unless they ask. Wait for a yes.
8. If the new greeting or prompt drops or softens a recording notice or an AI disclosure that the current text has, stop. Warn them, and save only after they confirm they want that notice weakened.
9. Save the previous values with remember, on a path named for that record, before you write. Include every field you are about to send, and the whole object when the write replaces one. This is the undo copy.
10. Read the record again immediately before the write. If it differs from the copy you merged, merge again and show the customer the new before and after. Then send the merged object.
11. Read the record once more after the write. Confirm the requested piece changed and the pieces you meant to keep are still there. Tell the customer the result.
12. Undo is one step. Read the backup you just saved. If that backup is missing or cut off, do not guess the old value. Say so. Otherwise show the restore, get a yes, re-read, and write the backup back with the same merge rules.
13. Copying an approved demo change onto the live assistant repeats steps 5 through 12 on the live record. Take a fresh backup of the live record first. One field at a time.