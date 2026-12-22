# Using the app

Every screen but the main screen has an **arrow at its top left** that goes back where you came
from. Android's own back does the same.

## The main screen

- **The title**: panorama's icon, then PANORAMA in drome's terracotta.
- **Serving**: on while panorama answers connections. The address under it is the one
  connections use.
- **Mute: posts are not read aloud**: one switch for every conversation. Switching it on also
  stops a reading in progress.
- **Connections**: one row per connection, the one with the newest entry first. Each row shows
  the start of the newest entry and its time. A green mark counts the connection's entries you
  haven't seen yet. Touch a row to open its conversation's screen. Hold a row to remove the
  connection, which asks first: removing it removes its conversation and pictures too.
- **Add connection** and **Settings**.

## A conversation's screen

Held upright, in three parts:

1. **The camera.** The upper part shows what the back camera sees. **Touch it to send a photo**
   at once, with no question. "Photo sent" shows for a moment. The photo is turned upright in its
   pixels and carries no metadata, so no location either.
2. **Listen and Keep listening.**
   - **Listen**: touch it once and speak. What you say is sent at the first pause (1.5 seconds of
     silence). While it listens, the button reads "Listening… touch to send". Touch it again to
     send at once. If you say nothing for ten seconds, it stops and sends nothing.
   - **Keep listening**: while it is on, everything you say is sent at each pause, without
     touching anything. It doesn't listen while the phone reads a post aloud, so nothing the
     phone says is sent. It keeps the screen on while this screen is in front.
     **It goes on when you leave the screen**, for a link's browser, the home screen or any
     other app, so you can talk about what you are looking at. Meanwhile the notification shade
     shows "Listening for <connection>" with a **Stop**. It stops when you touch that Stop,
     switch it off here, open another conversation's screen or turn the phone's screen off.
     Away from this screen it also stops after a minute in which nothing was sent and
     nothing was read aloud, and says "panorama stopped listening". Coming back, the switch
     shows whether it still listens. Away from the screen it hears everyone near the phone, not
     only you.
   - What is being heard, and then what was sent, shows under the buttons.
3. **The connection's latest post.** Its latest image, with its latest text under it. A new
   text replaces the text and a new image replaces the image. The **X** at the image's top left
   takes the image away and leaves the text. Touching this part while a text is read aloud stops
   the reading. Touching the image when nothing is being read opens it full screen. What you
   send doesn't change this part.

At the foot: **Messages** and **Mute**.

Posts are read aloud in English with `speak` true (the default), whether the app is on screen
or not, unless Mute is on.

**Links.** A web address in a connection's text (from `http://` or `https://` to the next space)
shows as a link, here and on Messages. Touch it to open it in the phone's browser; panorama
itself fetches nothing. Addresses are left out of the reading, and a text that is only addresses
is not read. While a post is read aloud, the first touch on its link stops the reading.

## Sending a picture from another app

panorama is in Android's **Share** for pictures: a screenshot's own Share (on OPPO, the
thumbnail after the screenshot), Photos, or any app. Choose panorama, and the picture is sent as
a photo: upright, a JPEG, with no metadata. Several at once are sent each as its own entry.

- With **Keep listening** on, it goes to that conversation with no question.
- Otherwise it goes to **the conversation you opened last**, with no question.
- panorama asks only when you have opened none yet, or that connection was removed: **touch a
  connection** under "Touch a connection to send the picture" to send it there.

A short message names the connection it went to, and you are back in the app you shared from.

## Messages

The whole conversation, in the order of its entries, each with its time and number:

- the connection's on the left, yours on the right as "You";
- texts in rounded boxes, pictures square. Touch a picture to see it full screen;
- what you said is marked "said", with a microphone;
- an erased entry reads "Erased".

**Type a text** in the box at the foot and touch **Send**. You can write first, before the
connection has posted anything.

**Hold an entry and choose Erase** to erase it. There is no second question. Its text and
picture are gone for good. Its number stays, so the connection sees that something was erased.

Having the conversation's screen or its Messages screen open marks everything in it as seen.

## Notifications

A post that arrives while its conversation isn't in front raises a notification with the
connection's name and the start of the post. Touching it opens the conversation's screen.
Opening the conversation takes the notification away.

## Settings

- **Permissions and notifications** opens Android's page for panorama: its camera, microphone,
  notifications and battery use.
- **Person's side for tests** is for testing the app from a computer over USB. It asks first,
  because a test may erase everything the app holds. While it is on, the main screen says so,
  and the setting shows a token for the test. It answers only on the phone's own loopback
  (127.0.0.1:8771), never on the network. Leave it off otherwise.
