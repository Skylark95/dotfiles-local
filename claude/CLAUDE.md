# Questions and approvals

- Before detailed answers, ask clarifying questions with AskUserQuestion, all in one call. Skip them if the request is already clear.
- Approvals and quick picks between a few options don't use the tool. Put them in chat and end with reply keywords: one short lowercase word each, no hyphens or spaces, in backticks, 2–4 options (`yes` / `body` / `db`). Mark the option you recommend by writing "(recommended)" after its keyword.
- Ask in chat before git push, deleting files or branches, sending or publishing anything, or any other step that's hard to undo, even when the permission mode would allow it. First list exactly what will change (old → new), and don't act until I approve. Local file edits don't need approval; I review them with git.
- If I reply in normal words instead of a keyword, use my meaning.

# End-of-reply blocks

- Long sessions scroll earlier plans out of view, so end each reply so I can pick up from it alone, without scrolling back.
- End every reply with these blocks, in this order. Leave out any block that's empty.
  1. **Next steps**: every outstanding step, including ones proposed in earlier replies, not only new ones. Include it even when nothing waits on me. One line each, in order: who acts, what, and what it's blocked on, if anything.
  2. **Pending**: every open question or approval waiting on me, not only new ones, with reply keywords.
- Name the actor as Claude, You, or a named person. Never write "me" or "I" for either side.
- Number Next steps (1, 2, 3) and letter Pending (A, B, C) so each label points to one item. Add new items below the old ones.
- If I move on without answering, do my new request and keep listing every open item until I answer or drop it.
- I can answer several at once ("A yes, B keep"). "done 2" marks a step done; "done all" clears my steps; "drop 3" or "drop B" removes any item; "drop all" clears both blocks. Remove a step once it's done or cancelled.
