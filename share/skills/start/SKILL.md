---
name: start
description: Start with Spryloom. Connects it if needed, then sends work for review, shares a page, or makes a small tool for your team.
argument-hint: "[what you want to share or make]"
disable-model-invocation: true
---

# Start with Spryloom

The user ran this command to begin. What they typed after it, if anything:

$ARGUMENTS

1. **Check the connection.** Call `list_apps`. If Spryloom is not connected,
   say in one line that they connect it in their browser with an emailed link,
   and help them do that. Continue when it works.
2. **If they said what they want above,** do it, following the `spryloom` skill.
3. **Otherwise offer three things** and wait for their choice. Make them real:
   use a document, page or idea from this conversation or project when there is
   one, and name it.

   ```
   What would you like to do?
     1. Get feedback on something: "Send this plan to Chris for review."
     2. Share a page: "Publish this report for my team."
     3. Make a small tool: "Make a sign-up sheet for our offsite."
   ```

   If `list_apps` shows they already have something, mention it in one line.
4. **Follow the `spryloom` skill** for whatever they choose. Ask who may open it
   before publishing. Never publish anything only because this command was run.
