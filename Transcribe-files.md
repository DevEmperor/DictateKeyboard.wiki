Dictate can transcribe audio and video files: voice messages from WhatsApp, Signal or Telegram, recordings, meetings, videos. The text appears on its own screen, where you can read it while listening, search it, copy or share it, or run a prompt over it ("summarise this").

## Opening a file

- **Share** an audio or video file from any app and choose **Transcribe**. "Open with Dictate" from a file manager works too.
- **Settings → Dictate → Transcribe a file**, or the small file icon next to **Dictate** on the settings home screen, opens a file picker.
- The [floating button's hold menu](Floating-button#the-hold-menu) can have a **Transcribe a file** entry.

Transcription starts on its own as soon as the file arrives.

<img src="images/transcribe-files/progress.png" width="300" alt="Transcribing"> <img src="images/transcribe-files/result.png" width="300" alt="The transcript">

## The screen

- **The header** shows the file name, its length and size, and the provider. The button on the right is the **language** (see below).
- **While it works**, one line names the current step (receiving the file, extracting the audio of a video, uploading, transcribing) over a progress bar. **Cancel** stops everything and takes you back to the app you shared from.
- **The player** lets you listen while you read.
- **The transcript** is editable, so you can correct it before copying.

Buttons below the text:

| Button | What it does |
|---|---|
| **Copy** | Copies the transcript. |
| Share | Shares the text with another app. |
| Save | Saves the text as a `.txt` file. |
| Try again | Transcribes the file again. |
| Rewording (magic wand) | Runs one of your [prompts](Rewording-and-prompts) over the transcript. Afterwards, **Undo** at the top of the same menu brings the original back. |
| Search | Finds words in the transcript; the arrows jump between matches. |

<img src="images/transcribe-files/rewording-menu.png" width="300" alt="Running a prompt over the transcript">

## The language

<img src="images/transcribe-files/language-menu.png" width="300" alt="The language menu">

The language button shows a globe for *Detect automatically*, or the language code. Tap it to pick another language: **Detect automatically**, your own [dictation languages](Dictation-languages), and every other language under **More languages**. The file is then transcribed again in that language.

The screen remembers its own language for the next file, independently of the keyboard. So you can dictate in one language and still transcribe voice messages in another, or leave this screen on *Detect automatically*. Until you pick something here, it follows the keyboard's language.

Picking the right language matters with some models: Whisper, for example, **translates** a message into the chosen language if it is spoken in a different one.

## Good to know

- The file is sent to your **transcription provider**, or stays on the phone with the [on-device engine](On-device-transcription).
- Your [custom words](Custom-words-and-mappings#custom-words) and the style example help the speech model here as they do in dictation, the example in the file's language. Auto-formatting, automatic prompts and mappings are **not** applied: it is someone else's speech, read as it was said. Run a prompt by hand if you want one.
- **Speed up audio** applies to files too.
- Long files are cut into pieces when they are bigger than the provider's upload limit (25 MB for OpenAI and Groq, for example). The cuts are made in pauses, never inside a word, and the texts are joined afterwards.
- The file format is detected automatically and converted when the provider needs a different one (WhatsApp's `.opus`, for example). From a video, only the sound is used.
- If History is on, the transcript is saved there too. File transcriptions don't count in the statistics.
- Turning the phone keeps everything; nothing is uploaded twice.
