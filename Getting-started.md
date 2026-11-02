This page takes you from installing Dictate to your first dictation, and shows where to find things in the settings.

## Install

Dictate Keyboard is available on [Google Play](https://play.google.com/store/apps/details?id=net.devemperor.dictate). Updates come through Google Play as well. If you used the older *Dictate* app (version 3), this is the same app: it updates in place and keeps your settings.

## The setup wizard

When you open Dictate for the first time, a short setup wizard starts. Each step continues by itself as soon as it's done; **Back** returns to the previous step.

### 1. Enable Dictate Keyboard

<img src="images/setup/step-1.png" width="280" alt="Step 1: Enable Dictate Keyboard">

Android requires every keyboard to be enabled before it can be used. Tap **Open System Settings** and switch on **Dictate** in the list of on-screen keyboards. Android shows a warning that a keyboard can collect what you type; that is Android's standard text for every keyboard that doesn't come with the phone. The wizard comes back by itself.

### 2. Select Dictate Keyboard

<img src="images/setup/step-2.png" width="280" alt="Step 2: Select Dictate Keyboard">

Tap **Switch Keyboard** and choose **Dictate** in Android's keyboard picker.

### 3. Microphone access

<img src="images/setup/step-3.png" width="280" alt="Step 3: Microphone access">

Tap **Grant microphone permission** and allow it (*While using the app*). Dictate needs it to record your voice.

If Android doesn't show the question any more (because you denied it before), allow the microphone in Android's settings: **Apps → Dictate → Permissions → Microphone**. Then close and reopen Dictate.

### 4. Allow notifications (Android 13 and newer)

Android asks whether Dictate may show notifications. Dictate shows one while the floating button records, while a speech model downloads and while your watch dictates through the phone, and it opens a crash report if the app crashes. Allowing and denying both continue.

### 5. Choose how Dictate transcribes

<img src="images/setup/step-5.png" width="280" alt="Step 5: Choose how Dictate transcribes"> <img src="images/setup/step-5b.png" width="280" alt="Step 5, more options">

Dictate turns your speech into text with a speech recognition service. There are four ways:

- **Buy credit in the app** ([Dictate Cloud](Dictate-Cloud)): no account and no API key. You buy dictation minutes through Google Play, and they never expire. The most convenient way, and somewhat more expensive than going to a provider directly. **Show credit packs** opens the store page.
- **Use your own AI provider**: you create an API key with a provider and pay them directly at their prices. Groq is free for everyday dictation. Takes about two minutes, see below.
- **On your device, offline**: download a speech model once. No account, no costs, and no audio ever leaves your phone. See below.
- **Your own server**: point Dictate at a speech server you run yourself, or any OpenAI-compatible service. This opens the provider settings (see [Transcription providers](Transcription-providers#adding-a-provider)).

**Set up later** skips this step. You can't dictate until a provider is set up, but you can do it any time under **Settings → Dictate → AI providers**.

#### Set up your own key

<img src="images/setup/own-key.png" width="280" alt="Setting up a Groq key">

An API key is like a personal password that lets Dictate use the service for you. The wizard recommends **Groq**:

1. Tap **Open Groq & create a key**.
2. Sign in with Google or your e-mail address.
3. Tap **Create API Key**, give it any name and confirm.
4. Copy the key (it begins with `gsk_`).
5. Come back to Dictate and tap **Paste API key**. Dictate shows the beginning and the end of the key with a ✓.
6. Tap **Save & continue**.

The provider becomes your transcription provider and, if it can also handle text, your provider for [rewording](Rewording-and-prompts) too. **Or type the key manually** shows a text field instead. **Use a different AI provider** lets you pick OpenAI, Gemini, Mistral, Soniox, Deepgram, ElevenLabs and others; the steps are the same. Treat your key like a password, and never post it anywhere.

#### On your device, offline

<img src="images/setup/on-device.png" width="280" alt="Choosing an on-device model">

The wizard suggests two speech models that suit your phone's language: a recommended one, and a more accurate but much bigger one. Tap **Download model**; once the download is finished, the model is used and the wizard continues. **Show all models** opens the full list. See [On-device transcription](On-device-transcription).

### 6. Dictate anywhere (optional)

<img src="images/setup/step-6.png" width="280" alt="Step 6: Dictate anywhere">

The [floating button](Floating-button) puts a small dictation bubble over any app, so you can dictate into any text field, even while you use another keyboard. It uses Android's accessibility settings. **Set up the floating button** finishes the wizard and opens its settings; **Skip — I'll use the keyboard** continues without it. You can set it up later at any time.

### 7. You're all set!

<img src="images/setup/step-7.png" width="280" alt="Step 7: You're all set">

**Start using Dictate** opens the settings. If you skipped the provider step, a tip reminds you to add one.

## Your first dictation

1. Open any app with a text field, or tap **Try out your setup** at the bottom of Dictate's settings.
2. The Dictate keyboard opens. Tap the **microphone** on the right above the keys and speak.
3. Tap the button again (it now shows a send arrow) to stop. A moment later your text appears.

[Dictation basics](Dictation-basics) explains the rest: holding the microphone instead of tapping, pausing, cancelling, and what the messages mean.

If the keyboard that opens isn't Dictate, tap the keyboard icon next to **Try out your setup** and choose Dictate.

## Finding your way in the settings

<img src="images/start/settings-home.png" width="280" alt="The settings home screen"> <img src="images/start/settings-home-2.png" width="280" alt="The settings home screen, scrolled">

Open the **Dictate** app to get to the settings.

- **Dictate** holds everything about dictation: providers, rewording, languages, the floating button, history. The small icon next to it transcribes an audio file ([Transcribe files](Transcribe-files)).
- The rows below are the keyboard: layouts, theme, size, Smartbar, typing, gestures, clipboard, emoji, translation.
- **Other** has the settings app's own look and language, and backups ([Backup, privacy & other settings](Backup-privacy-and-other-settings)). **Help** opens this wiki, **About** has the version, the changelog and the feedback address.
- After your first dictation, a **Time saved** card at the top shows how much time dictating saved you; tap it for [statistics](History-and-statistics#statistics).
- A red or yellow card at the top means Dictate is no longer enabled or selected as your keyboard. Tap it to fix that.

### Try out your setup

At the bottom of most settings screens is a text field, **Try out your setup**. Tap it to open the keyboard right there and see what a setting does, or to try a dictation without sending anything. The keyboard icon on its right switches keyboards. What you type there isn't saved.

### Searching the settings

<img src="images/start/search-results.png" width="280" alt="Searching the settings">

The **magnifier** at the top of the settings home screen searches every setting. It also knows other words for them: "height" finds *Keyboard size*, "slow" finds *Request timeout*. Tap a result and Dictate opens the screen and briefly highlights the setting.

## What's new after an update

After an update with new features, Dictate shows a short tour of what's new. Its buttons take you straight to a new setting; press back to return to the tour. **Skip** closes it. You can take any tour again under **Settings → About → What's new**. The full list of changes is under **Settings → About → Changelog**.
