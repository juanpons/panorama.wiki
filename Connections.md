# Connections

A connection is a program you let reach the phone: an MCP client holding a token panorama made
for it, under a name. Each connection sees its own conversation and no other.

## Add a connection

1. On the main screen, touch **Add connection**.
2. Give it a name: 1 to 64 of `a-z`, `0-9` and `-`. `person` is not allowed.
3. panorama shows the connection's **token** and the **endpoint**,
   `http://<phone-address>:8770/mcp`. Copy both.

The token is shown **once**. Leave the screen or touch "Done", and panorama never shows it
again: it keeps only what the token is checked against. If the token is lost, remove the
connection and add it again.

The connection sends the token in every request as `Authorization: Bearer <token>`.

## Remove a connection

Hold its row on the main screen and confirm. Its token stops working at once (401), and its
conversation, entries and pictures are deleted from the phone. A connection added later under
the same name starts an empty conversation, numbered from 1.

## Connect Claude Code

Claude Code connects to panorama as a remote MCP server over HTTP. Keep the token out of files
you share, for example by reading it from an environment variable:

```
claude mcp add --transport http panorama http://<phone-address>:8770/mcp --header "Authorization: Bearer $PANORAMA_TOKEN"
```

In PowerShell the variable is written `$env:PANORAMA_TOKEN`. Claude Code keeps the header, with
the token in it, in its own settings: keep those to yourself.

The session then has the tools `post` and `messages` (see [Tools](Tools)). For example, ask it to
post "Show me the back of the router" and wait for your photo with `messages` and `wait`.

The computer and the phone must reach each other: the same Wi-Fi, or a VPN both are on.

## Connect Claude's chat (Claude Desktop)

Claude Desktop's chat reaches panorama through `mcp-remote`, which needs Node.js (`npx`). Add an
entry under `mcpServers` in `%APPDATA%\Claude\claude_desktop_config.json`, then quit and start
Claude Desktop again:

```json
"panorama": {
  "command": "npx",
  "args": ["-y", "mcp-remote", "http://<phone-address>:8770/mcp", "--allow-http",
           "--header", "Authorization:${AUTH_HEADER}"],
  "env": { "AUTH_HEADER": "Bearer <token>" }
}
```

Paste the token yourself, and keep the file to yourself: the token is in it. The header is
passed through `AUTH_HEADER` because `mcp-remote` splits arguments at spaces.

The chat sees your texts, what you say and your photos. It posts texts, which the phone reads
aloud, but it cannot post a picture, as that needs the picture's bytes sent to panorama first
(see [Tools](Tools)). To show you something from the web, it posts **the address of the web
page**, which the phone shows as a link you touch and does not read aloud.

## Connect drome

panorama serves its own drome template and skill, so drome installs it as a Tool in one step.
You need drome 0.2.0, or one built from drome's commit `f330678` or later.

1. **On the phone,** add a connection named `drome` and copy its token. It is shown only once.
2. **On drome's host,** store the token as a Secret:

   ```bash
   drome secret set panorama-drome --stdin
   ```

   Paste the token, press Enter, then press **Ctrl-D**. drome answers with the Secret's name and
   version, never the token. Never give the token as an argument, because it would stay in the
   shell's history. See "Storing a secret" on the page "Concepts and Manifests" of drome's guide.
   <!-- public URL: link drome's wiki here once its public address is known -->
3. **Install it:**

   ```bash
   drome install mcp://<phone>:8770/mcp --credential panorama-drome
   ```

   drome reads the template and the skill from the phone and answers:
   - the Tool `panorama` and its version;
   - `messages`, of class `reads`;
   - `post`, of class `acts` with the risk class `message-person` (a message to you, not a send to an outside party);
   - the skill `panorama`.
4. **Check it:**
   - `drome calls` lists `panorama.messages` and `panorama.post`.
   - `drome skill get panorama` gives the skill.

Sessions then call it through drome, for example
`drome call panorama.post <file>` with `{"text": "Hello from drome"}` in the file. drome adds
the token, records each call and carries pictures both ways. A job's node is granted
`panorama`, or `panorama.post` alone.

**Holding a node's post for you.** A node's post is held for your approval only when the node
declares `approval: {mode: each}`. Without it, the post goes out at once.

**After an update of panorama, install it again.** drome reads the template and the skill only
when it installs. Until you install again, it goes on using the ones it has, with no warning.
It refuses calls (`tool-changed`) only when a call's description or parameters change.

To remove it, run `drome delete Tool panorama`. Its calls and its skill go with it.

Before relying on it, you can check panorama against drome's tool specification:

```
DROME_TOOL_CREDENTIAL=<token> drome tool check mcp://<phone-address>:8770/mcp
```

panorama passes every rule from T-1 to T-12 and from T-14 to T-16.

## What a connection cannot do

- Turn on the camera or the microphone. Only the person does, on a conversation's screen.
- See another connection's conversation, or the person's side.
- Make panorama call it. panorama only answers. A connection that wants the person's next entry
  calls `messages` with `wait`.
