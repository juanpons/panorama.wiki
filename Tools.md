# Tools

panorama is an MCP server (Streamable HTTP) at `http://<phone>:8770/mcp`, with a connection's
token as `Authorization: Bearer <token>`. A request with no valid token is answered 401. It
serves two tools. Each acts on the calling connection's own conversation: no argument names a
conversation.

A tool's answer is in the result's `structuredContent`. An error is a result with
`isError: true`, its `structuredContent` holding `error` (one of the words below), and its first
text block beginning with that word.

## post

Shows the person a text, an image, or both. It adds an entry and answers `{"seq": <n>}`, the
entry's number.

| Argument | |
|---|---|
| `text` | Up to 65,536 bytes of UTF-8 |
| `image` | `{"artifact": "sha256:<hex>", "bytes": <n>}`: a JPEG or PNG the connection sent first (below) |
| `speak` | Whether the phone reads the text aloud. Default `true` |

At least one of `text` and `image` is required.

A web address in `text` shows on the phone as a link the person touches, and is not read aloud.
To show something from the web with MCP alone (Claude's chat, say), post the address of the page
that shows it: a picture needs its bytes `PUT` to the artifact route first, which such a client
cannot do. Through drome, post the picture itself.

| Error | When |
|---|---|
| `bad-arguments` | Neither `text` nor `image` |
| `message-too-long` | The text is over 65,536 bytes; the error gives both numbers |
| `artifact-not-found` | The connection never sent that digest |
| `not-an-image` | The bytes are neither JPEG nor PNG; `_meta` carries `drome/complaint` with the digest |

A refused `post` adds nothing. A `post` whose `_meta` repeats a `drome/idempotencyKey` the
conversation already took answers that entry's number and adds nothing.

## messages

Reads the conversation above a number.

| Argument | |
|---|---|
| `after` | Give the entries numbered above this. Default 0, the whole conversation, old entries and all |
| `wait` | Seconds to wait for the next entry when there is none above `after`, 300 at most |

It answers `{"entries": [...]}`, in order, each with:

- `seq`, its number;
- `from`, `person` or the connection's name;
- `at`, when it was added;
- `kind`: `text`, `voice` (a transcript of what the person said) or `photo`;
- its `text`, its `image` (`{"artifact", "bytes", "mediaType"}`), or both;
- `erased: true`, with no text or image, for an entry the person erased.

**Read from where you are.** A first read with no `after` gives everything the conversation
holds, which in a connection used before may be weeks of entries. Keep the last `seq` you were
given and pass it as `after`, so each entry comes once. To start clean, remove the connection
on the phone and add it again.

**Photos are shown, not only named.** The result's `content` holds an image block for each new
photo, at most its newest four: a JPEG whose longer side is at most 1,568 pixels. A model reading
the conversation sees the picture.

**Waiting.** With `wait` and nothing new:

- a client that declares MCP's tasks gets a task, which completes with the next entry;
- any other client is held up to `wait` seconds, then answered with what arrived, or nothing.

## The artifact routes

Under the endpoint, with the connection's token:

| Request | Does |
|---|---|
| `PUT /mcp/artifacts/<hex>` | Stores the body, whose SHA-256 must be `<hex>` (else 400). At most 32 MiB (else 413) |
| `HEAD`, `GET /mcp/artifacts/<hex>` | 200 and the bytes, for an artifact this connection sent or an unerased entry of its conversation names; 404 otherwise |

To post an image: `PUT` its bytes, then `post` with `image` naming its digest and size. To get a
photo at full size: `GET` the artifact the entry names.

## Resources

panorama also serves two resources, read with `resources/list` and `resources/read` behind a
connection's token, as drome reads them when it installs panorama:

| URI | Type | What |
|---|---|---|
| `drome://tool.yaml` | `application/yaml` | panorama's drome template: its calls and their classes |
| `skill://panorama/SKILL.md` | `text/markdown` | the skill: how a session talks with the person through panorama |

Both are the repository's `specs/drome/` files, byte for byte. A resource panorama doesn't have
is the error `-32002`.

## An example

```
# send a PNG, then post it with a caption
curl -X PUT --data-binary @label.png -H "Authorization: Bearer $T" \
  http://<phone-address>:8770/mcp/artifacts/$(sha256sum label.png | cut -d' ' -f1)
```

Then call `post` with
`{"text": "Is this the right cable?", "image": {"artifact": "sha256:<hex>", "bytes": <size>}}`,
and `messages` with `{"after": <seq>, "wait": 120}` for the person's answer.
