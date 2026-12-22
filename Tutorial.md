# Tutorial: ask your assistant about an object you photograph

You take a photo of an object with the phone. Your assistant, on the computer, says what the
object is, finds its specifications, opens the maker's page for it, and posts the object's name
and the page's address back to the phone.

panorama is used **alone** here, with no drome: the assistant is connected straight to the
phone, as a connection.

| What | Which | What it does here |
|---|---|---|
| The phone | panorama 0.1.0, Serving on | sends your photo and what you say; shows and reads the answer |
| The connection | one you added, for example `claude` | the assistant's conversation with you |
| The assistant | an MCP client that sees pictures and searches the web; this page uses Claude Code | reads the photo, finds the object, posts back |

> **Run once, in another form.** The owner of the project ran this example on 2026-12-21, with
> the Claude desktop app and Claude Opus 5.5, connected straight to panorama 0.1.0 on an
> Android 13 phone. The object was a computer mouse. The assistant read the photo with
> `messages`, named the mouse's make and model, searched the web, opened the maker's page for it
> and showed its specifications. The post back to the phone is not in that run's record. The
> steps below were written from that run and from panorama's specs, and were not run again as
> they are written here.

<p align="center"><img src="images/tutorial-mouse-preview.png" alt="The run of 2026-12-21: the assistant reads the photo with panorama's messages and names the mouse; beside it, the maker's page shows its specifications" width="546"></p>

<p align="center"><em>The run of 2026-12-21. Left: the assistant reads the photo with panorama's <code>messages</code> and names the object. Right: the maker's page it opened, at the specifications.</em></p>

Before you start, install the app and switch Serving on ([Installation](Installation)), then
add a connection and connect your assistant to it ([Connections](Connections)). The first time you touch the camera's picture or
"Listen", Android asks for the camera or the microphone: allow them.

## 1. Start from an empty conversation

A read with no number gives the **whole** conversation. In a connection you have used before,
that is every old text and photo, and an assistant may answer about an old photo instead of the
new one.

- With a connection you just added, there is nothing to do: its conversation is empty.
- With a used one, either remove the connection and add it again, which empties it and gives a
  new token, or keep it and say so when you ask, as step 4 does: *only the last photo, and what
  I said after it*.

## 2. Send the photo

On the phone:

1. On panorama's main screen, touch the connection's row. Its conversation's screen opens, with
   what the back camera sees in its upper part.
2. Point the phone at the object.
3. **Touch the camera's picture.** The photo is sent at once, with no question, and "Photo sent"
   shows for a moment.

The photo is sent upright, with no location in it.

## 3. Say what you want

Still on the conversation's screen:

1. Touch **Listen**. The button reads "Listening… touch to send".
2. Say: *Tell me what this photo is.*
3. Stop talking. After a second and a half of silence, what you said is sent as text, and shows
   under the buttons.

You can type it instead: touch **Messages**, write in the box at the foot, and touch **Send**.

Nothing happens on the computer yet. panorama calls no one: the photo and the sentence wait in
the conversation until the assistant reads them.

## 4. Ask your assistant

On the computer, in Claude Code, ask:

- *Read my messages on panorama: only the last photo, and what I said after it. Say what the
  object is and find its specifications. Open the maker's page for it. Then post its name and
  that page's address to my phone.*

What the assistant does, and what you see:

1. **It calls `messages`.** The answer holds the entries, and shows the photo itself to the
   model, so it sees the picture and not only its name.
2. **It says what the object is**, and searches the web for its specifications.
3. **It opens the maker's page**, where it has a browser, as the Claude desktop app has. With
   none, it gives you the address.
4. **It calls `post`** with a short text holding the name and the address, such as
   `It is a <make and model>. https://<the maker's page>`.

Claude Code asks before it first uses each tool: allow `messages` and `post`.

## 5. On the phone

- The phone **reads the name aloud**, and shows the text in the lower part of the conversation's
  screen. With that screen not in front, a notification names the connection too.
- **The address is a link.** It is not read aloud. Touch it, and the page opens in the phone's
  browser. panorama itself fetches nothing.

The assistant cannot post a picture it found on the web with panorama's two tools alone. It
posts the address of the page that shows it, as it did here.

## 6. Go on by voice

To keep talking without touching the computer, ask the assistant once:

- *Wait for what I send on panorama and answer each on the phone, until I say stop.*

It then calls `messages` with `wait`, which holds each read for up to 300 seconds until you
send something, and reads again after each answer.

On the phone, switch **Keep listening** on: everything you say is sent at each pause, with no
touch. It goes on listening while you look at the page in the browser, with a **Stop** in the
notification shade, and stops by itself after a minute of silence away from panorama. It hears
everyone near the phone, not only you.

## Three things to know

- **You start everything.** No assistant can turn on the camera or the microphone. It can only
  ask, in a post.
- **You can erase.** On the Messages screen, hold an entry and choose **Erase**. Its text or
  picture is gone for good, and the assistant sees only that something was erased.
- **The skill.** panorama serves a skill, `skill://panorama/SKILL.md`, that tells an assistant
  how to talk with you through it: short texts, addresses in place of pictures, one line printed
  for each entry. A client that reads MCP resources can read it from the connection.
  [Tools](Tools#resources) lists it.
