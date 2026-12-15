The floating button lets you dictate into **any app, with any keyboard**. A small button appears next to the text field you are typing in; tap it, speak, tap again, and the text lands in the field. You can keep Gboard, Samsung Keyboard or any other keyboard and still use Dictate's transcription, prompts and settings.

<img src="images/floating/bubble-recording-caption.png" width="320" alt="Recording with the floating button"> <img src="images/floating/bubble-done-1.png" width="320" alt="The text has landed">

## Setting it up

<img src="images/floating/setup-not-enabled.png" width="250" alt="Setup"> <img src="images/floating/disclosure-dialog.png" width="250" alt="What the service does"> <img src="images/floating/options-1.png" width="250" alt="The options">

1. Open **Settings → Dictate → Floating dictation button** and switch on **Floating dictation button**.
2. Tap **Accessibility service**. A dialog explains what the service does. Tap **Open settings**.
3. In Android's accessibility settings, find **Dictate floating button** and turn it on. Android shows its standard warning for accessibility services (see [Is it safe?](#is-it-safe-what-the-accessibility-service-can-see)).
4. Come back to Dictate: all options are now shown.

The button only appears where you can type: when a text field is selected.

## Using the button

| You… | What happens |
|---|---|
| **Tap** it | Recording starts. The button turns red and, in the Pill style, shows a timer and a waveform. |
| **Tap** it again | Recording stops and is transcribed. The button spins, then a **green check** confirms the text arrived. |
| **Tap** it while it transcribes | The request stops, but the recording is kept; the next tap sends it again. |
| **Hold** it | Opens the **hold menu** with your prompts and actions (see below). |
| **Drag** it | Moves it. It snaps to the nearer side and remembers its place, per app if you like. |

While it records, two small buttons can appear beside it: **✕** cancels the recording and **⏸** pauses it. Right after a dictation, **↶ Undo** removes the text that was just inserted. Choose which of these you want under **Extra buttons**.

**Live caption:** with [real-time transcription](Realtime-and-live-preview) set to *Show the text while I speak* and a provider that streams, a small caption above the button shows what is being recognised, like subtitles. The field itself gets the text when you stop. In [long-form mode](Long-form-dictation), a **Next** button appears beside the floating button and the finished parts show in the caption.

The floating button uses the same settings as the keyboard: the same provider, languages, prompts, auto-formatting, long-form and real-time settings, and **Auto-enter** from the [Output settings](Dictation-basics#output-settings).

## The hold menu

<img src="images/floating/hold-menu.png" width="320" alt="The hold menu">

Hold the button to open a menu with:

- the actions you choose under **Hold menu**: your **transcription languages** (switch the language for the next dictation), **Transcribe a file**, **History** and **Dictate settings**;
- the **Live prompt**: speak an instruction ("write a polite reply that I can't make it", "translate the selected text into Spanish");
- all your saved [prompts](Rewording-and-prompts). A prompt works on the selected text in the field, or on the whole field if nothing is selected; a snippet inserts its text.

Tap outside the menu to close it.

## Settings

<img src="images/floating/options-2.png" width="300" alt="More options">

| Setting | Default | What it does |
|---|---|---|
| **When to show** | As soon as a text field is selected | **As soon as a text field is selected**: whenever a field has focus. **Only while a keyboard is open**: only while an on-screen keyboard is up (useful if an app selects its message box as soon as you open a chat). **Also with the Dictate keyboard**: also while the Dictate keyboard is open, which normally hides the button because it has its own microphone. |
| **App visibility** | Every app | Show the button in every app, only in apps you pick, or in every app except the ones you pick. |
| **Button style** | Pill | **Pill** (grows to show a timer and waveform), **Ring**, **Orb**, **Cloud**, **Aurora**, **Lattice**. |
| **Button size** | Medium | Small, Medium or Large. |
| **Snap to edge** | on | After dragging, the button moves to the nearest side. Off: it stays where you drop it. |
| **Button color** | Dictate blue | The idle colour. Recording red, rewording purple and the green check stay as they are. |
| **Fade when idle** | on | Shrinks to a small, faint dot after a few seconds. Tap it to dictate; dragging wakes it without recording. |
| **Remember position per app** | on | Each app keeps its own button position. |
| **Extra buttons** | Cancel recording | **Cancel recording** (✕), **Pause recording** (⏸) and **Undo** (↶). Undo needs **Remember last dictation** (Settings → Dictate → Output). |
| **Copy every dictation to clipboard** | off | Also copies each dictation, so you can paste it yourself if inserting ever fails. |
| **Hold menu** | none | The actions shown in the hold menu, see above. |

<img src="images/floating/when-to-show-dialog.png" width="250" alt="When to show"> <img src="images/floating/button-style-dialog.png" width="250" alt="Button style"> <img src="images/floating/extra-buttons-dialog.png" width="250" alt="Extra buttons">

The button vibrates on taps exactly when the keyboard's keys do: **Settings → Keyboard → Sounds & Vibration**.

### App visibility

<img src="images/floating/app-visibility.png" width="300" alt="App visibility">

Choose **Only the apps below** or **Every app except those below** and tick the apps in the list. In an app you leave out, the button is never drawn and Dictate doesn't read its text fields. One list serves both modes, so switching keeps your selection.

## How the text gets into the other app

Android doesn't let one app type into another, so the floating button inserts through the accessibility service. It inserts at the cursor the way a keyboard does where Android allows it, and otherwise falls back to other methods. Afterwards it checks that the text really arrived.

- If an app refuses the text, there is no green check. The text is put on the clipboard instead, and a message tells you to long-press the field and paste.
- Some phones show their own "copied" notice whenever something goes to the clipboard; no app can hide that.
- Text boxes inside other keyboards (for example Gboard's translate box) can't be reached.
- In **password fields** dictation works, but the text is never saved to History.

## Is it safe? What the accessibility service can see

When you enable it, Android warns that the service could have **full control** of your device. That warning is the same for every accessibility service. What Dictate's service actually does:

- It notices **when a text field is selected**, so the button can appear.
- It reads **that field** to place your text at the cursor and to check that it arrived. When you run a prompt, the selected text (or the whole field) is sent to your rewording provider, as on the keyboard.
- It knows **which app is in front**, for the per-app position and App visibility.
- It does **not** collect, store or share any other screen content. In apps you leave out under App visibility, it doesn't read the fields at all.

**Banking and security apps:** some apps refuse to run, or show a warning, as soon as *any* accessibility service is switched on. Every app can see which services are on, and Dictate cannot hide that; App visibility doesn't help there. While you use such an app, switch the service off (see below), or dictate with the Dictate keyboard or [voice input](Voice-input-for-other-apps), which don't need the accessibility service.

**Turning it off completely:** the switch in Dictate only hides the button. To turn the service off, tap **Accessibility service** in the floating button settings (it opens Android's settings) and switch **Dictate floating button** off.

## Good to know

- The button hides while the Dictate keyboard is open (unless you chose *Also with the Dictate keyboard*), when the screen is off, and while another app uses Dictate as its voice input.
- A recording keeps running when you switch apps. If the screen turns off during a recording, it is stopped and kept, and offered the next time you open the Dictate keyboard.
- If a dictation fails, a short message appears; when the recording was kept, the next tap sends it again.
- If the button doesn't appear in an app, try **When to show → As soon as a text field is selected**, and check **App visibility**.
- If the button no longer appears anywhere and the **Accessibility service** row says *On, but not running*, Android isn't running the service although it is switched on. Switch it off and on again. See [the FAQ](FAQ-and-troubleshooting#the-button-doesnt-appear-in-any-app).
