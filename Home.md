# panorama user guide

**panorama** brings programs to a person holding a phone, the way a messaging app brings people.
Each program you let in is a **connection** with a **conversation** of its own:

- **You send it** photos, what you say (as text recognised on the phone), typed texts, and
  pictures shared from any other app, such as a screenshot.
- **It posts back** texts, images and links. The phone shows them and reads the texts aloud,
  leaving the links out.

A connection is any MCP client: a Claude Code session, Claude's chat in Claude Desktop, or a
drome job. This guide uses panorama on its own, an assistant connected straight to the phone;
[Connect drome](Connections#connect-drome) is the one section for use with drome.

panorama is an Android app. It serves two MCP tools, `post` and `messages`, from the phone itself,
over the local network.

## What it gives you

- **Hands-free use.** A conversation's screen shows the camera, a "Listen" button and the
  connection's latest post. One touch of the camera's picture sends a photo. One touch of
  "Listen" sends what you say once you pause, and "Keep listening" sends at every pause.
- **Talk while you look at something else.** "Keep listening" goes on when you leave panorama,
  for a link the connection sent or any other app, with a **Stop** in the notification shade.
  Away from panorama it stops by itself after a minute of silence.
- **Send what is on the screen.** Take a screenshot and **Share** it to panorama: it goes to the
  conversation that is listening, or the one you opened last.
- **Links, not downloads.** A web address in a post is a link you touch to open in your
  browser. panorama itself fetches nothing.
- **You start everything.** Only you turn on the camera or the microphone. No connection can,
  and panorama calls no one: connections call it.
- **No sound leaves the phone.** Speech is recognised on the phone, offline, and only the text is
  sent.
- **Your conversation is yours.** You can erase any entry, and removing a connection removes its
  token, conversation and pictures.

## This guide

| Page | What it covers |
|---|---|
| [Installation](Installation) | Installing the app, the permissions it asks for, and serving |
| [Using the app](Using-the-app) | The main screen, a conversation's screen, sharing a picture, Messages and Settings |
| [Connections](Connections) | Adding a connection, and connecting Claude Code, Claude's chat or drome to it |
| [Tutorial](Tutorial) | Send a photo of an object from the phone; your assistant says what it is and posts the maker's page back |
| [Tools](Tools) | `post`, `messages` and the artifact routes, with their arguments and errors |
| [Troubleshooting](Troubleshooting) | When speech, reading aloud, serving or the icon don't behave |

## Where it stands

As of 2026-11-27, the service and the Android app are both built, and every change has been
tried on an Android 13 phone (OPPO Find X5 Lite). panorama now serves its own drome template and
skill, and drome installs it in one step (see [Connect drome](Connections#connect-drome)). That
was tried with a drome on another machine, including a job that asked the person questions on
the phone. The first release, `panorama-v0.1.0`, was made on 2026-11-27. `post`'s risk class is `message-person` (since `specs-v18`).

The design, the specs and the run notes are in panorama's repository: `DESIGN.md`, `specs/` and
`test/runs/`.
<!-- public URL: link the repository and its release here once the public address is known -->
