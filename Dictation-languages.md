Dictate can transcribe more than a hundred languages. You choose the ones you speak, and switch between them on the keyboard with one tap. "Detect automatically" lets the speech model work out the language by itself.

## Choosing your languages

<img src="images/languages/languages-screen.png" width="300" alt="Transcription languages"> <img src="images/languages/selected-languages-dialog.png" width="300" alt="Selecting languages">

**Settings → Dictate → Transcription languages**

| Setting | Default | What it does |
|---|---|---|
| **Selected languages** | Detect automatically, English (plus your phone's language on a new install) | The languages you dictate in. In the dialog, your selected languages and "Detect automatically" are at the top; all others follow below the line. |
| **Active language** | Detect automatically | The language the next dictation is transcribed in. The language button on the keyboard changes the same setting. |
| **Follow the keyboard language** | off | When you switch the keyboard's language, dictation switches too, if that language is one of your selected languages. |

<img src="images/languages/active-language-dialog.png" width="300" alt="Active language">

## Switching on the keyboard

<img src="images/dictation/language-menu.png" width="320" alt="Long-press the language button for the list">

During a recording, the [recording bar](Dictation-basics#the-recording-bar) has a language button: a globe stands for *Detect automatically*, otherwise it shows the language code (EN, DE, ZH…).

- **Tap** it to switch to the next of your selected languages.
- **Long-press** it to pick from the list.

The choice is kept for the next dictations. A [real-time](Realtime-and-live-preview) dictation that has already started keeps its language.

The [floating button](Floating-button#the-hold-menu) has its own language list in its hold menu, and [shared files](Transcribe-files) have their own language button.

## Detect automatically, or pick a language?

- **Detect automatically** works well for most providers and is the simplest choice if you switch languages often.
- **Picking the language** helps when detection goes wrong, for example with short dictations, strong accents or similar languages. Some models (Whisper, for example) **translate** your speech into the picked language when it doesn't match what you said, so pick the right one or use detection.

When *Detect automatically* is active and you have selected two to six languages, providers that accept a list of languages (OpenAI's gpt-transcribe models, Soniox, Gemini) are told to detect among **your** languages only. That makes detection more reliable.

## Follow the keyboard language

With **Follow the keyboard language** on, switching the keyboard layout (for example from English to German) also switches the dictation language, as long as German is one of your selected languages. Opening the keyboard never changes it, so a language you picked by hand stays until you switch the keyboard language. It never switches to *Detect automatically*.
