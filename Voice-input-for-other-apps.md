Many keyboards and apps have their own microphone button. Dictate can be the voice input behind that button, so you can keep your keyboard and still dictate with your Dictate provider, languages, prompts and on-device models. Unlike the [floating button](Floating-button), this needs no accessibility permission.

Android offers three ways for an app to ask for voice input, and **the keyboard or app with the microphone button decides which one it uses**. Dictate supports all three.

## 1. Dictate voice input (for HeliBoard, OpenBoard and similar keyboards)

<img src="images/voice-input/voice-ime-panel.png" width="320" alt="The Dictate voice input panel">

Keyboards based on Android's open-source keyboard (HeliBoard, OpenBoard, the AOSP keyboard…) switch to "the voice input method" when you press their microphone. Android then replaces the keyboard with Dictate's voice panel.

**To set it up:** in Android's settings, open the keyboard list (often *System → Keyboard → On-screen keyboard* or *Manage keyboards*; it differs between phones) and turn on **Dictate voice input**. If Google voice typing is also turned on there, keyboards may pick it first; turn it off.

**Using it:** press your keyboard's microphone. The panel shows **Listening…**. Speak, then tap anywhere on the panel to send; it also stops by itself three seconds after you stop speaking. The text is typed into the field, and your keyboard comes back. If something fails, the panel offers **Try again**.

## 2. The voice popup (for apps that ask Android for speech)

<img src="images/voice-input/voice-popup.png" width="320" alt="The Dictate voice popup">

Many apps launch Android's standard "recognise speech" request from their microphone button, for example search boxes. Dictate answers with a small popup: speak, then tap the card to send, or tap outside it to cancel. The text goes back to the app.

There is nothing to set up. If several apps can answer, Android asks which one to use.

## 3. The system speech recognizer

Some apps and keyboards use Android's built-in speech recognizer. If you set Dictate as the phone's **default voice recognition service**, those apps dictate through Dictate without showing anything of Dictate: the app stays on screen and inserts the text itself. Where this setting lives depends on the phone (often under *Default apps → Digital assistant* or *Voice input*); some phones hide it.

It listens until three seconds after you stop speaking, gives up after eight seconds of silence, and records at most three minutes per request.

**Android 15 and newer:** Android no longer lets a speech recognizer from an app store use the microphone on its own when another app calls it. The calling app then gets a permission error (error 9) and no text. It works while Dictate's accessibility service is on (the one the [floating button](Floating-button) needs, under Android's *Settings → Accessibility*): it keeps Dictate allowed to record. You don't have to use the button for that.

## Which keyboards use which

| Keyboard | How to dictate with Dictate |
|---|---|
| **Gboard** | Its microphone always uses Google's recognizer; no other app can take it over. Use the [floating button](Floating-button). |
| **HeliBoard, OpenBoard, AOSP keyboard** | Path 1: turn on Dictate voice input. |
| **Microsoft SwiftKey** | Path 2, once *Rich input → Multi-modal voice typing* is off in SwiftKey and Google voice typing is turned off. SwiftKey often loses the text on its way into the app, especially on Android 17. That is a SwiftKey bug that Dictate can't work around. Use the [floating button](Floating-button) instead. |
| Apps with a search microphone | Usually path 2 or 3. |

## Good to know

- All three paths use your Dictate settings: provider and model, active language, auto-formatting and automatic prompts. They always record first and transcribe at the end (no real-time, no long-form).
- While one of them is listening, the floating button hides.
- **Keep screen awake** works with Dictate voice input (path 1) and the voice popup (path 2), as on the keyboard. With the system speech recognizer (path 3) the screen belongs to the calling app, so Dictate can't keep it on there.
- While the Dictate keyboard or the floating button is dictating, a request from another app is refused at once with "recognizer busy" (error 8). Your own dictation goes on.
- Dictate voice input (path 1) keeps password and PIN fields out of History. With the system speech recognizer (path 3), the calling app doesn't say what kind of field it is, so those dictations are always recorded in History (if History is on).
- On phones whose system languages don't include English, keyboards might not find Dictate voice input in older versions of Dictate. Adding English as a second system language works around it.
