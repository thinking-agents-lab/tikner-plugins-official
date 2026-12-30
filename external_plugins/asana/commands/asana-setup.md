---
description: Set up the Asana V2 MCP server connection (one-time OAuth app + tikner mcp add)
argument-hint: "[client_id]"
---
Help me connect Tikner Code to Asana's V2 MCP server (https://mcp.asana.com/v2/mcp). The client id I gave, if any: "$ARGUMENTS".

Asana's V2 server needs an OAuth app of my own (it registers no client on the fly). Walk me through these steps, one at a time, and wait for me after each step that I do myself:

1. If I gave no client id: tell me to create an app in the Asana developer console (https://app.asana.com/0/my-apps): "Create new app", any name (for example "Tikner Code"), then in its OAuth settings add the redirect URL `http://127.0.0.1:8765/callback` (8765, or another free port I choose between 1024 and 65535), and copy its client id. If the app shows a client secret, tell me to keep it in an environment variable, `ASANA_CLIENT_SECRET`, and never paste it here.
2. Give me the command to run, with my client id and the same port:

   ```bash
   tikner mcp add asana https://mcp.asana.com/v2/mcp --client-id <client id> --callback-port 8765 -s user
   ```

   Add `--client-secret '${ASANA_CLIENT_SECRET}'` when the app has a secret: the file keeps the variable's name, never the secret.
   `-s user` makes the server mine, for every repository; `-s project` instead writes it to this repository's `.tikner/mcp.json`, for the team (each person still signs in with their own Asana account).
3. Tell me to run `/mcp asana` and sign in to Asana in the browser that opens.
4. Then check that it works: list my Asana workspaces with the server's tools, and show me the result.

By default Tikner may call only the tools the server marks read-only. Creating or changing tasks needs those tools allowed: tell me that I can add each one with `-t <tool name>` to the `tikner mcp add` command (run it again), and that this is my choice to make.

Never ask me to paste a token or a secret in the conversation.
