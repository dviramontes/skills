---
name: plannotator-annotate
description: Open Plannotator's annotation UI for a markdown file, plain-text config file (.yaml, .json, .toml, .ini, .csv, .log, …), HTML file, URL, or folder and then respond to the returned annotations.
---

# Plannotator Annotate

Use this skill when the user wants to annotate a document in Plannotator instead of reviewing it inline in chat.

Run with Bash and wait for the browser session to finish:

```bash
plannotator annotate <path-or-url>
```

- Address returned annotations directly.
- If the session closes without feedback, say so briefly and continue.
- For `"decision": "approved"`, carry any `"feedback"` into later work.
  Do not revise the approved document based on those notes.
- If the command reports that the arguments could not be resolved to a file,
  URL, or folder, work out which target the user means and re-run the command
  yourself with that concrete path or URL.

Do not ask the user to paste a shell command into the chat. Run the command yourself.
