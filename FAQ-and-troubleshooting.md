Common problems, what causes them, and what to do. If your problem isn't here, see [Getting help](#getting-help) at the end.

**Contents:** [Dictation](#dictation) · [Waiting and errors](#waiting-and-errors) · [Rewording and providers](#rewording-and-providers) · [Bluetooth](#bluetooth) · [Floating button](#floating-button) · [Voice input for other keyboards](#voice-input-for-other-keyboards) · [Keyboard](#keyboard) · [Backups](#backups) · [About the app](#about-the-app) · [Error messages](#error-messages)

## Dictation

### No speech detected

<img src="images/dictation/no-speech.png" width="300" alt="No speech detected">

Before a recording is sent, Dictate checks on the phone whether it contains speech (**Skip silent recordings**, on by default). This prevents "ghost text" like *Thanks for watching* that speech models invent for silence, and requests you'd pay for. Nothing is sent and nothing is saved.

If you did speak:

- **Very quiet speech or whispering** can fall below the check. Speak a little louder, or turn **Skip silent recordings** off (**Settings → Dictate → Recording**). Whispered passages inside a longer dictation can also be shortened by **Trim long pauses**; turn that off if you often whisper.
- **The microphone delivered silence.** Usually another app is using the microphone (a call, a screen recorder that records sound), the microphone is blocked in Android's quick settings (Android 12 and newer), or a Bluetooth headset hears nothing (see [Bluetooth](#bluetooth)). Close the other app, check the microphone tile in the quick settings, and try **Audio input source → Default microphone**.
- **To find out what was recorded**, turn **Skip silent recordings** off and **Keep audio** on (**Settings → Dictate → History**), dictate once, and play the recording back in the history.

### A word I never said appears now and then

The speech model picked it from your **Custom words** (**Settings → Dictate → Formatting & vocabulary**). That list is a hint for the model, not a rule, and the model sometimes uses it too eagerly.

- Keep the list short. Only about 150 words are read; anything beyond that is silently left out.
- For fixes and long lists, use **Custom mappings** instead ("what the model writes → what you want"). They are applied after transcription, so they always work, also on-device.

See [Custom words & mappings](Custom-words-and-mappings).

### The text comes out in the wrong language

With **Detect automatically**, the model guesses the language for every recording, and short recordings are easy to misjudge. Tick only the languages you actually speak under **Settings → Dictate → Transcription languages**, or pin the language you need with the language button in the recording bar. Some providers (Groq, for example) take only one language per request. See [Dictation languages](Dictation-languages).

### On-device: missing periods, no capital letters, or too many periods

Whisper models punctuate where you pause and don't capitalise after a period, and the phone has no text fixer of its own. **Auto-formatting** only acts on spoken commands ("comma", "new paragraph") and never adds punctuation by itself.

- Use a model that punctuates well itself (Parakeet or Canary), see [On-device transcription](On-device-transcription#which-model).
- Or save a rewording prompt like *"Add missing punctuation and capitalise sentence starts. Change nothing else."* with **Apply automatically** on. This needs a rewording provider with internet. See [Rewording & prompts](Rewording-and-prompts).

### Every dictation ends with a period, even a short note

Speech models end what they write with a period, so "buy tofu" comes out as "Buy tofu.". Turn on **Leave off the final full stop** under **Settings → Dictate → Output**: a dictation that is a single sentence then ends without one. A dictation of several sentences keeps all its punctuation. See [Output settings](Dictation-basics#output-settings).

### On-device is slow, even for a short sentence

Whisper models always work through a 30-second window, however short the recording. The model is also loaded into memory the first time and unloaded when the phone needs memory. For short dictations, Parakeet, Canary or SenseVoice are much faster.

### My style prompt or custom words are ignored on-device

On-device models don't take a prompt at all. Use **Custom mappings**, or a rewording prompt with **Apply automatically**.

### The microphone sometimes does nothing

You probably held it a little too long for a tap (more than 0.3 s) and too short for a voice message (less than 1 s); such recordings are dropped. Tap quickly, or hold for more than a second. See [Dictation basics](Dictation-basics#tap-or-hold).

### Can I dictate with the screen off or locked?

No. Turning the screen off ends a recording; it is kept, and the keyboard offers it as **Interrupted** the next time it opens. Android doesn't let apps use the power button, and a locked phone has no text field to type into.

### Does Dictate work with TalkBack?

The Smartbar microphone works with TalkBack (it reads *Dictate*, *Stop*, *Cancel*), and a vibration tells you when recording starts. The letter keys can't be used with TalkBack yet. In real-time mode with the loudspeaker on, the microphone picks up what TalkBack reads aloud.

## Waiting and errors

### It stays on "Transcribing…" for a long time

<img src="images/dictation/transcribing.png" width="300" alt="Transcribing">

Each request may take as long as the **Request timeout** (**Settings → Dictate → AI providers → Request timeout**, 120 seconds by default). The seconds are counted next to *Transcribing…*.

- **Stop** it with the stop button. The recording is kept: tap **Stopped, recording kept** to send it again, or send it later from the **History** panel (↻).
- A small **detour icon** next to *Transcribing…* means the [fallback](Transcription-providers#choosing-the-transcription-provider-and-a-fallback) took over.
- With **real-time** on a slow connection, Dictate first sends what you said that is still waiting on the phone. That can take a while, but nothing is lost. See [On a slow connection](Realtime-and-live-preview#on-a-slow-connection).

### "Request timed out"

The network is slow, the server is slow, or the recording is long. Raise the **Request timeout**, try a faster provider, or use [long-form dictation](Long-form-dictation) for long recordings. *On-device transcription too slow* means the on-device engine ran out of the same time.

### "No connection – try on-device"

Your provider couldn't be reached. Set up an [on-device model](On-device-transcription) and choose it as the **Fallback** in the Transcription dialog: then dictation keeps working without signal.

### "Recording too long or too large"

The recording is bigger than the provider accepts (OpenAI: 25 MB, about 13 minutes). **Save audio** stores it in *Downloads/Dictate*. Then [transcribe the saved file](Transcribe-files): long files are cut into pieces automatically. For long recordings, use [long-form dictation](Long-form-dictation) from the start.

### "Check your API key"

The provider refused the key.

- Enter the key again; the key icon in the provider's settings opens the provider's key page. **Test connection** makes a real request to check it.
- Keys belong to a region: an EU key from Soniox or OpenRouter only works with the EU region selected.
- **You use on-device and still see this?** The live prompt chip and the command word send your words to the *rewording* provider, which has no key. Set one up, or switch off **Settings → Dictate → Rewording (AI) → Enable rewording**.

### "Quota or limit reached"

You reached a limit of your provider account (free tier, credit, rate limit). Scaleway: a new account has no quota at all until a payment method is added.

### "Model not available for this key"

The key works, but the provider does not let it use that model. Two common reasons:

- **An OpenAI project that only allows certain models.** OpenAI refuses every other model for the project's keys. Allow the model in your OpenAI project's settings (*Limits*), or choose a model the project allows in the provider's settings in Dictate.
- **A model that no longer exists**, or a typo in the model name. Pick a current one with the magnifier next to the model field.

With real-time on, the project also has to allow the **Real-time model** (*gpt-live-transcribe* by default). If it doesn't, there is no message: no live text appears, and the recording is transcribed the normal way after you stop. Allow the model, or set the **Real-time model** to one the project allows, such as *gpt-transcribe*.

The gear on the message opens the provider's settings.

### "Choose a rewording model for …"

The rewording provider has no default model of its own (Mistral AI, xAI, Together AI, DeepInfra, DeepSeek, Ollama, your own servers), and none is set. Pick one in that provider's **Rewording model** field; nothing is sent until then.

### "Transcription failed" or another message

Tap the message: **Error details** shows the provider's own error text, which usually says what's wrong. The full list is in [Error messages](#error-messages).

## Rewording and providers

### Rewording takes 10–20 seconds, or "Rewording failed – raw text inserted"

Usually the rewording model no longer exists, or isn't a chat model (a real-time model, for example). Rewording has its own provider and model, separate from transcription: check **Settings → Dictate → AI providers → Rewording** and the **Rewording model** in that provider's settings.

### Rewording comes back empty or is slow

"Thinking" models spend part of their answer budget on thinking. Set **Reasoning effort** to *No thinking* in the rewording provider's settings (**Settings → Dictate → AI providers**, tap the provider); if your model doesn't offer that, pick the lowest value it lists. *Provider default* lets the provider decide, which may be *Medium*, and on Ollama, models such as Qwen think whenever nothing is said.

### OpenAI is retiring older models

OpenAI switches off gpt-5, gpt-5-mini, gpt-5-nano, gpt-5-pro, o3 and o3-pro on 11 December 2026; gpt-4o, gpt-4o-mini, gpt-4.1 and gpt-4.1-mini on 14 January 2027; and whisper-1 and the gpt-4o transcribe models on 26 February 2027. Dictate's own defaults use none of them. If you chose one of them yourself, pick a newer model in the OpenAI provider settings before then. OpenAI recommends *gpt-6.2-sol* for gpt-5, gpt-5-pro, o3 and o3-pro, *gpt-6.1-terra* for gpt-5-mini, *gpt-6-luna* for gpt-5-nano and the gpt-4 models, and *gpt-transcribe* for the transcription models.

### Dictate says a provider switches off my model

When a provider announces a date on which it stops serving a model, Dictate tells whoever has chosen that model for transcription, real-time, rewording or the fallback:

- **In the Smartbar**, once per model: for example *OpenAI switches off gpt-5 on 11 Dec 2026*. **Change** opens **AI providers**; the ✗ hides the notice.
- **In the provider's settings**, a red line under the model field gives the date and the model the provider recommends instead.
- **After the date**, a request the provider refuses says *OpenAI switched off gpt-5* instead of *Model not available for this key*, and the error details name the recommended model. Dictate also recognises the providers' own wording for this, so a model it has no date for is named the same way.

Dictate never swaps the model for you, since the replacement may be priced differently. An empty model field follows Dictate's default for that provider, and those defaults are kept current, so it never needs this.

### Claude, Together, DeepInfra, DeepSeek or Ollama can't transcribe

These providers have no speech recognition; they can only reword. Use another provider or [on-device](On-device-transcription) for transcription. With Ollama you can run a speech server next to it.

### Gemini fails with an error 400

In October 2026, Google's batch model *gemini-3.5-transcribe* refused every request from some keys with *"Thinking is not enabled for this model"*, and its free tier allows only a few requests a minute. When the model refuses a recording, Dictate now sends it to *gemini-3.6-flash* instead, so the dictation still goes through. If that fails too, tap the message to see Google's answer. Choose another **Transcription model** in the Gemini settings if it keeps happening.

### The connection test says "connected", but dictation fails

The test checks the key with a real request, but not every model and every setting. Check the model names in the provider's settings, and tap the error message for details.

## Bluetooth

### My Bluetooth headset records silence, plays a "call ended" tone, or the text stays empty

Dictate starts recording before some headsets (intercoms in particular) have their microphone link ready. This is a known problem. Until it's solved, turn off **Settings → Dictate → Recording → Bluetooth microphone**: Dictate then records with the phone's microphone.

## Floating button

### Green check, but no text appeared

The app rebuilt its text field or refused the text. Dictate checks whether the text really arrived and tries another way. If it still fails, you see *This app wouldn't take the text. It's on your clipboard — long-press the field and paste.* The dictation is also in the History. A recording with no speech ends with a green check without text, too.

### Samsung shows "Copied to clipboard" after every dictation

Samsung shows that message whenever an app copies something, and it can't be switched off. Dictate only copies as a last resort, unless **Copy every dictation to clipboard** is on in the floating button settings. Turn it off.

### The button doesn't appear in any app

Open the floating button settings and look at the **Accessibility service** row.

- *Not enabled yet*: the service is off. Android switches it off when Dictate is force-stopped, by **Force stop** in the app info or by a cleaner app. Tap the row and switch it on again.
- *On, but not running*: the switch is on, but Android doesn't run the service. This happens while an automation tool is connected, and on some phones when the system keeps Dictate from starting in the background. Tap the row and switch **Dictate floating button** off and on again. If it keeps happening, set Dictate's battery usage to **Unrestricted** and allow it to start automatically, if your phone has such a setting.
- *Enabled*: the service runs. Check **When to show** and **App visibility**, and that you tapped into a text field.

### The button appears although no keyboard is open

The app has selected a text field (Gmail's inbox search, for example). Set **When to show** to **Only while a keyboard is open**. See [Floating button](Floating-button#settings).

### My banking app complains about an accessibility service

Any app can see that an accessibility service is switched on. **App visibility** keeps the floating button away from an app, but it can't hide that the service exists. Switch the floating button's service off while you use such an app, or dictate with the Dictate keyboard there, which needs no accessibility permission. See [Is it safe?](Floating-button#is-it-safe-what-the-accessibility-service-can-see)

### The floating button doesn't type while I speak in real-time mode

That's by design: it streams in the background and inserts the text at the end, because typing live into another app goes out of sync. Its caption shows the words while you speak.

## Voice input for other keyboards

### The microphone of another keyboard opens a separate Dictate window

The calling keyboard decides how voice input is shown; Dictate can't keep the other keyboard on screen. Gboard's microphone always uses Google. See [Voice input for other apps](Voice-input-for-other-apps).

### With SwiftKey's microphone, the text never appears in the app

Dictate transcribes and hands the text to SwiftKey, and SwiftKey is the one that types it into the app. On Android 17 it often fails at that step and discards the text; FUTO Voice Input has the same problem with SwiftKey. Dictate can't fix this from its side. Use the [floating button](Floating-button), which types the text in itself and leaves SwiftKey as your keyboard. Details in [Voice input for other apps](Voice-input-for-other-apps).

### "Dictate voice input" isn't offered on a phone that isn't set to English

In Dictate 6.4.0 and older, the voice input was only offered when English was one of the phone's languages. This is fixed in the next version. Until then, add English as a second phone language, enable **Dictate voice input** in Android's keyboard list, and make sure Google voice typing is off.

## Keyboard

### The keyboard is too tall or too small

**Settings → Keyboard → Keyboard size** opens the keyboard with handles to drag. The size is saved per language and per orientation. See [Keyboard size & layout](Keyboard-size-and-layout).

### The keyboard fills the whole screen in landscape

That is Android's full-screen input on short screens. **Settings → Keyboard → Landscape fullscreen input** controls it.

### No keyboard at all, for example on a tablet with a keyboard cover

Android hides on-screen keyboards while a hardware keyboard is connected. Turn on **Settings → Other → Physical keyboard → Show on-screen keyboard**. See [Physical keyboard](Physical-keyboard).

### Enter in a terminal app makes a new line instead of running the command

Long-press **Enter** and choose **↵**: it sends a real Enter key press. To make every Enter do that, turn on **Settings → Keyboard → Enter as a key press**. See [Utilities](Utilities#enter-as-a-real-key-press).

### Caps lock stays on when I switch apps

**Settings → Typing → Remember caps lock state** is on. Switch it off.

### Key sounds don't play

By default Dictate follows Android's **Touch sounds** setting, which is off on many phones. And on vibrate or silent, Android mutes key sounds in any case. A note under **Settings → Keyboard → Sounds & Vibration** says which applies. See [Themes, sounds & vibration](Themes-sounds-and-vibration).

### A typo isn't corrected, or a correct word is

See [Typing & suggestions](Typing-and-suggestions): **Auto-correct strength**, your personal dictionary, and how one backspace undoes a correction.

## Backups

### Someone asked me for my backup to help with a problem

Never post a backup publicly: with **API keys and passwords** ticked, it contains your keys in plain text. Untick it, or share through **Third-party app via share menu** (which unticks it for you). If a backup with keys has been shared, change the keys at the provider. See [Backup, privacy & other settings](Backup-privacy-and-other-settings#back-up-data).

### I forgot the password of my backup

Then that backup can't be restored. The password is the key to the file: Dictate doesn't keep it anywhere, and there is no way around it. Make a new backup from the phone that still has your settings, with a password you'll keep.

### After restoring, my prompts appear twice

That was an older version: **Merge** added the whole backup, so restoring it twice listed every prompt twice. Since the update after 6.4.0 it only adds what you don't have yet. Duplicates from before stay until you delete them; or restore the prompts once with **Erase and overwrite**.

### My settings were gone after a crash

If Dictate can't read its settings when it starts, it keeps the file and starts with defaults. A red card on the settings home screen, *Your settings could not be read…*, offers to bring them back.

## About the app

### Where can I get Dictate? Is there an APK or an F-Droid version?

Dictate is sold on [Google Play](https://play.google.com/store/apps/details?id=net.devemperor.dictate), and updates come through Google Play. There are no APK downloads; the [releases on GitHub](https://github.com/DevEmperor/DictateKeyboard/releases) are the changelog. The app is open source (Apache 2.0), so you are welcome to build it yourself from the [repository](https://github.com/DevEmperor/DictateKeyboard) (it needs JDK 21).

### Does Dictate cost anything besides the app?

The speech recognition does, unless you use it on your phone: you pay your provider directly (Groq has a free tier), or buy [Dictate Cloud](Dictate-Cloud) credit. [On-device transcription](On-device-transcription) costs nothing.

### Is what I type sent anywhere?

No. Typing stays on the phone. Only what you dictate goes to your transcription provider, and only text you reword goes to your rewording provider. See [Privacy](Backup-privacy-and-other-settings#privacy).

## Error messages

Tap any message in the Smartbar to see **Error details** with the provider's full text.

| Message | Meaning | What to do |
|---|---|---|
| **No speech detected** | No speech was found; nothing was sent. | See [No speech detected](#no-speech-detected). |
| **No API key set – configure it in the Dictate settings.** | The active provider has no key. | Add a key under **AI providers**. |
| **Check your API key** | The provider refused the key. | See [Check your API key](#check-your-api-key). |
| **Model not available for this key** | The key works, but may not use the model. | See [Model not available for this key](#model-not-available-for-this-key). |
| **Choose a rewording model for …** | The rewording provider has no model set and no default. | Set its **Rewording model**. |
| **Quota or limit reached** | A limit of your provider account. | Check your account at the provider. |
| **Recording too long or too large** | Over the provider's upload limit. | **Save audio**, then use long-form. |
| **Text too long to reword** | The text is over the rewording model's limit. | Reword shorter parts. |
| **Audio format not supported** | The provider refused the audio format. | **Save audio**; try another provider. |
| **Request timed out** | No answer within the Request timeout. | Raise the timeout, or **↻ Try again**. |
| **On-device transcription too slow** | The on-device engine ran out of time. | Use a faster model, or raise the timeout. |
| **No internet connection** | The phone is offline. | **↻ Try again** when you're back online. |
| **Provider unavailable – try again** | The provider has a problem on its side. | **↻ Try again** later. |
| **No connection – try on-device** | The provider can't be reached. | Set up on-device as the fallback. |
| **Credit used up** | Your Dictate Cloud credit is gone. | **Top up credit**. |
| **Transcription failed.** / **Unknown error during transcription.** | Something else went wrong. | Tap for details. |
| **Rewording failed – raw text inserted** | Rewording failed; your plain dictation was kept. | Check the rewording model. |
| **This app wouldn't take the text. It's on your clipboard…** | The floating button couldn't insert. | Paste it yourself. |
| **Recording failed – grant the microphone permission.** | The microphone couldn't start. | Allow the microphone; close other apps using it. |
| **Stopped, recording kept** / **Stopped, recording in History** | You stopped a transcription; the audio was kept. | Tap to send it again. |
| **Interrupted (0:12)** | A recording was cut off (keyboard closed, screen off). | Continue, send or delete it. |
| **Retrying… (2)** | Dictate is trying again by itself. | Wait. |

## Getting help

- **E-mail:** **Settings → About → Feedback & support**.
- **GitHub:** [Issues](https://github.com/DevEmperor/DictateKeyboard/issues) for bugs and ideas, [Discussions](https://github.com/DevEmperor/DictateKeyboard/discussions) for questions.

Please include the app version (**Settings → About → Version**, tap to copy), your phone model and Android version, the provider you use, and the text from **Error details**. Never include your API key or a backup with keys.
