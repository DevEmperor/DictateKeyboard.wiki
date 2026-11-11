This page explains how dictating with the Dictate keyboard works: starting and stopping a recording, the recording bar, what happens while your speech is transcribed, and what the messages in the Smartbar mean. At the end you find every setting under **Settings → Dictate → Recording** and **Output**.

Before your first dictation you need a transcription provider: a cloud service with your own API key, [Dictate Cloud](Dictate-Cloud) or the [on-device engine](On-device-transcription). The setup wizard asks for one; you can change it any time under **Settings → Dictate → AI providers** (see [Transcription providers](Transcription-providers)).

---

## The microphone button

<img src="images/dictation/keyboard-idle.png" width="320" alt="The keyboard with the microphone button on the right of the Smartbar">

The microphone sits at the right end of the Smartbar, the bar above the keys. Its icon shows what it will do:

| Icon | State | A tap… |
|---|---|---|
| Microphone | idle | starts a recording |
| Send arrow | recording | stops and sends the recording for transcription |
| Stop square | transcribing, rewording, or recording in real-time mode | stops (see [Stopping](#stopping-a-transcription)) |

## Tap or hold

There are two ways to record, and both work at the same time (as long as **Hold to record** is on, which is the default):

- **Tap** the microphone, speak, and tap it again to send. Good for longer dictations; your hands are free while you talk.
- **Press and hold** the microphone, speak, and let go to send, like a voice message in a chat app.

<img src="images/dictation/hold-to-record.png" width="320" alt="Holding the microphone"> <img src="images/dictation/hold-slide-cancel.png" width="320" alt="Sliding left to cancel">

While you hold, the microphone grows and two gestures are available:

- **Slide left** towards the bin to throw the recording away. When you reach the bin, the recording is deleted right away, before you let go.
- **Slide up** into the lock to keep recording without holding. The recording bar comes back, and you send with a tap on the microphone.

How long you hold decides what happens:

| You let go after… | What happens |
|---|---|
| less than 0.3 s | counts as a **tap**: the recording starts and keeps running |
| 0.3 s to 1 s | nothing: the short recording is dropped without a request |
| more than 1 s | the recording is **sent** |

So if the microphone sometimes seems to do nothing, you probably held it a little too long for a tap and too short for a voice message. Tap quicker, or hold for more than a second.

If **Hold to record** is off, holding the idle microphone opens a file picker instead, and the audio or video file you pick is transcribed into the field.

## The recording bar

<img src="images/dictation/recording-bar.png" width="320" alt="The recording bar">

While you record, the Smartbar becomes the recording bar. The keys stay usable.

- **Bin**: cancels the recording. Nothing is sent.
- **Red dot and timer**: the dot reacts to your voice (see **Recording indicator** below).
- **Language button**: a globe means *detect automatically*; otherwise it shows the language code (EN, DE…). **Tap** it to switch to your next language, **long-press** it for the list. See [Dictation languages](Dictation-languages).
- **Pause / resume**: pauses the microphone. Paused time is not recorded.
- **Send arrow**: stops and sends.

<img src="images/dictation/language-menu.png" width="320" alt="The language list from a long press">

In [long-form mode](Long-form-dictation) the pause button is replaced by **Next**.

While you record you can also tap prompt buttons to queue them for this dictation; see [Rewording & prompts](Rewording-and-prompts#prompts-while-you-dictate-queued-prompts).

## Transcribing

<img src="images/dictation/transcribing.png" width="320" alt="Transcribing"> <img src="images/dictation/transcribed.png" width="320" alt="The text is inserted">

After you send, the Smartbar shows **Transcribing…**. After a second a small counter shows how long it has taken. Then the text is inserted at the cursor, with a space in front of it when needed. Dictated into the middle of a sentence, it also ends without the full stop the speech service adds, and with a space before the word that follows.

- A **phone icon** after "Transcribing…" means the transcription runs on your phone.
- A **detour icon** means your provider could not be reached and your fallback provider took over (see [Transcription providers](Transcription-providers)).
- **Retrying… (2)** means a connection problem or a busy server: Dictate retries up to three times, three seconds apart, within the request timeout. A refusal from the provider (for example a wrong key) is not retried.

If [automatic prompts or auto-formatting](Rewording-and-prompts#automatic-prompts) are on, they run next, and the Smartbar shows their names.

### Stopping a transcription

<img src="images/dictation/stopped-kept.png" width="320" alt="Stopped, recording kept">

Tap the stop square while **Transcribing…** to abandon the request. The recording is not lost: **Stopped, recording kept** appears with **↻ Try again** and **✕**. Tapping stop while a rewording runs cancels the rewording and inserts nothing.

## Messages in the Smartbar

Real errors are red; information is shown in the normal colour. Tap a message to see the provider's full error text. Messages with a button stay until you react; the others disappear after a few seconds.

| Message | What it means and what to do |
|---|---|
| **No speech detected** | Dictate heard no speech, so nothing was sent and nothing was billed. If you did speak, the microphone delivered silence; see [FAQ](FAQ-and-troubleshooting#no-speech-detected). |
| **No API key set** / **Check your API key** | The provider has no key, or refused it. The gear button opens the provider settings. |
| **Request timed out**, **No internet connection**, **Provider unavailable** | The request failed. **↻ Try again** sends the same recording again. |
| **No connection – try on-device** | There is no connection and no on-device fallback is set up. |
| **Credit used up** | Your [Dictate Cloud](Dictate-Cloud) credit is gone; **Top up credit** opens the store. |
| **Recording too long or too large**, **Audio format not supported** | Sending it again would fail the same way, so **Save audio** stores the recording in *Downloads/Dictate*. |
| **Rewording failed – raw text inserted** | An automatic prompt failed; your plain dictation was inserted. |

<img src="images/dictation/no-speech.png" width="320" alt="No speech detected">

## Interrupted recordings

<img src="images/dictation/interrupted-chip.png" width="320" alt="An interrupted recording">

If the keyboard closes during a recording (you switch apps, hide the keyboard) or the screen turns off, the recording is stopped and kept. The next time the keyboard opens you see **Interrupted (0:03)** with three buttons:

- **Microphone**: continue recording; both parts are sent together.
- **↻**: transcribe what was recorded.
- **✕**: delete it.

Starting a new recording instead deletes the kept one. With **Instant recording** on, interrupted recordings are not kept.

---

## Recording settings

<img src="images/dictation/recording-settings-1.png" width="300" alt="Recording settings, top"> <img src="images/dictation/recording-settings-2.png" width="300" alt="Recording settings, bottom">

**Settings → Dictate → Recording**

| Setting | Default | What it does |
|---|---|---|
| **Hold to record** | on | Hold the microphone to record, let go to send (see [Tap or hold](#tap-or-hold)). Off: holding the idle microphone picks an audio file to transcribe. |
| **Real-time transcription** | Off | Transcribe while you speak. See [Realtime & live preview](Realtime-and-live-preview). |
| **Long-form dictation** | Off | Long dictations in parts. See [Long-form dictation](Long-form-dictation). |
| **Pause other audio** | on | Pauses music and videos while you record. If another app takes the audio (a call, for example), the recording pauses. |
| **Bluetooth microphone** | off | Records through a connected Bluetooth headset. See below. |
| **Audio input source** | Default microphone | Which microphone mode Android uses (see below). |
| **Keep screen awake** | on | Keeps the screen on while you record and while the text is transcribed and reworded. |
| **Recording indicator** | Follows your voice (Dot) | How the red dot shows that you are heard: **No animation**, **Pulsing**, **Follows your voice (Dot)** or **(Wave)**, a small live waveform. |
| **Skip silent recordings** | on | Checks on the phone whether the recording contains speech before it is sent. Silent recordings are not sent, which avoids "ghost text" and wasted requests. |
| **Trim long pauses** | on | Shortens pauses longer than about 2 s before sending. Nothing you said is cut; uploads are faster and cheaper. |
| **Speed up audio** | Off | Sends the recording faster (1.0× to 2.0×) without changing the pitch. Providers bill by duration, so 1.5× costs about a third less. Up to 1.5× there was no measurable loss of accuracy; from 1.75× words become harder to recognise. Not used for on-device transcription. |
| **Instant recording** | Off | Starts a recording as soon as the keyboard opens (see below). |

<img src="images/dictation/audio-source-dialog.png" width="250" alt="Audio input source"> <img src="images/dictation/instant-recording-dialog.png" width="250" alt="Instant recording">

**Audio input source:**

- **Default microphone**: the normal microphone with the phone's audio processing.
- **Voice recognition**: tuned for speech with less processing. Try it if transcriptions are inaccurate.
- **Unprocessed (raw)**: no processing at all.
- **Voice communication**: works even when another app uses the microphone, but may be less accurate.

On some Samsung phones, *Unprocessed* and *Voice communication* deliver silence outside of calls. If you get **No speech detected** after changing this, switch back to *Default microphone*.

**Instant recording:**

- **Every time the keyboard opens**: a recording starts whenever the keyboard appears on a text field.
- **Only after switching to Dictate Keyboard**: only right after you switch from another keyboard to Dictate.
- **Also in number fields**: off by default, so number, phone and date fields don't start a recording.

In some chat apps, instant recording can also start after you send a message, because the app clears and refocuses the field.

**Bluetooth microphone:** when a Bluetooth headset with a microphone is connected, Dictate records through it; otherwise it uses the phone's microphone. If the headset disconnects during a dictation, recording continues on the phone's microphone. A headset that connects during a dictation is used from the next one. On a few phone and headset combinations the Bluetooth microphone records only silence; if you then see **No speech detected**, turn this setting off.

## Output settings

<img src="images/dictation/output-settings.png" width="300" alt="Output settings">

**Settings → Dictate → Output**

| Setting | Default | What it does |
|---|---|---|
| **Auto-enter** | off | Presses Enter after the text is inserted. In chat apps this usually sends the message. |
| **Instant output** | on | Inserts the whole text at once. Off: the text is typed out letter by letter. |
| **Typing speed** | 5 | How fast the text is typed out when Instant output is off (1 = slow, 10 = fast). |
| **Break into paragraphs** | Off | Starts a new paragraph at the next sentence end after this many words (5 to 100). Only for plain dictations, not for reworded text. |
| **Leave off the final full stop** | off | A dictation that is a single sentence ends without a period, which suits notes, list items and chat replies. A dictation of several sentences keeps every mark, and "?" and "!" always stay. Dictate again right behind it and the period comes back. |
| **Match the first letter to the sentence** | on | Speech services start every dictation with a capital letter. Dictated into the middle of a sentence, the first word is written small ("We met *again*", "Ich habe *gestern* angerufen"), and after a full stop, "?" or "!" it gets a capital. Nouns, names and "I" keep their capital: the keyboard's word list decides, so this works for the languages you have added to the Dictate keyboard, and only while it is in use. After an abbreviation ("e.g."), "..." or ":" the word is left as it was. |
| **Resend button** | on | Keeps a failed recording so you can send it again with **↻ Try again**. |
| **Haptic feedback** | off | Vibrates when a recording starts and stops, when the text is ready and when a rewording is done. |
| **Remember last dictation** | on | Keeps your last dictation so the floating button can undo it and the classic layout can insert it again. Never kept for password fields or in incognito mode. |

## The classic layout

<img src="images/dictation/dictate-home.png" width="300" alt="The Dictate settings">

People who know Dictate from version 3 can bring back its record-first layout: **Settings → Dictate → Dictation layout → Classic dictation layout**.

- **Classic layout only**: a big Record button replaces the typing keyboard. To type, switch to another keyboard.
- **Classic layout, swipe for keyboard**: the classic layout is the start view; a clear sideways swipe flips to the normal keyboard and back.

In the classic layout you tap **Record** to start and long-press it to transcribe an audio file. You can choose the buttons of its action row (up to 20, in two rows), the number of prompt rows, and the characters you get by holding Enter and swiping sideways.
