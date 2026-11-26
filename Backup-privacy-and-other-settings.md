This page covers the **Other** screen (the look and language of the settings, the cache, backups), where your audio and text go, what the app keeps on your phone, and the **About** screen.

## Other

<img src="images/other/other-screen.png" width="300" alt="Settings → Other">

**Settings → Other**

| Setting | Default | What it does |
|---|---|---|
| **Settings theme** | System default | Light or dark look of the **settings app** (not the keyboard; that's under [Theme](Themes-sounds-and-vibration)). *System default (AMOLED)* and *AMOLED Dark* use pure black. |
| **Settings accent color** | Dictate blue | The accent colour of the settings app. On Android 12 and newer, *Material You* follows your wallpaper. **Default** resets it. |
| **Settings language** | System default | The language of the settings app. The keyboard follows its own [keyboard languages](Layouts-and-languages). |
| **Show app icon in launcher** | on | Hides the app icon. Android 10 and newer don't allow this, so there it's always on. |
| **Physical keyboard** | — | See [Physical keyboard](Physical-keyboard). |
| **Clear cache** | — | Deletes temporary files the app can create again: a shared file being transcribed, downloaded GIFs, decoded images. Your history, recordings, settings and dictionaries are not touched. The cache is also emptied every time the app starts fresh. |

The settings app is fully translated into 21 languages: Arabic, Bulgarian, Catalan, Chinese (Simplified), Chinese (Traditional, Taiwan), Czech, Dutch, French, German, Hungarian, Indonesian, Italian, Japanese, Latvian, Polish, Portuguese, Portuguese (Brazil), Russian, Spanish, Turkish and Ukrainian. In the other languages you'll see some screens partly in English.

## Back up data

<img src="images/more/backup.png" width="300" alt="Back up data">

**Settings → Other → Back up data** saves your settings and data into one `.zip` file.

**Destination:**

- **Local file system**: Android asks where to save the file.
- **Third-party app via share menu**: sends it to another app (mail, cloud storage, messenger). This choice **unticks *API keys and passwords*** for you; you can tick it again.

**What to back up** (all ticked by default, except the clipboard):

| Item | Contains |
|---|---|
| **Preferences** | Every setting: providers and models, style prompt, custom words and mappings, statistics, custom symbols. |
| **API keys and passwords** | Your provider keys, your Dictate Cloud access and recovery code, proxy passwords, your GIF key. Unticked, they are left out: the providers stay chosen but read as *not set up*. |
| **Saved rewording prompts** | Your prompts. |
| **History** | Your dictation history, with any kept recordings. |
| **Personal dictionary and learned words** | Words you added, words learned from typing, learned word pairs. |
| **Keyboard extensions** / **Theme extensions** | Imported layouts and themes. |
| **Clipboard history** | Text, images and videos from the clipboard history (off by default). |

Not in a backup: downloaded speech models, translation models and typing dictionaries (they download again when needed).

<img src="images/more/backup_password.png" width="300" alt="Password protection">

**Password protection:** tick **Encrypt with a password** at the bottom and type the password twice (at least 8 characters). The whole file is then encrypted (AES-256), keys included, and its name ends in `_encrypted.zip`. Only that password opens it again: if you forget it, nobody can restore the backup, not even you. Dictate 6.4.0 and older can't open an encrypted backup and report it as an invalid archive.

> **Without a password, the backup isn't encrypted.** With *API keys and passwords* ticked, anyone who has the file can use your providers at your expense, and your Dictate Cloud credit. The yellow note at the top says what the archive will contain. Keep such a backup to yourself or protect it with a password; if one has been shared, create new keys at the provider.

## Restore data

<img src="images/more/restore.png" width="300" alt="Restore data">

**Settings → Other → Restore data**

1. Choose the **Restore mode**:
   - **Merge with current data** (default): settings from the backup are applied; keys already on the phone stay wherever the backup has none. Prompts and history entries from the backup are **added** to yours, unless you already have them: restoring the same backup twice changes nothing the second time. The dictionary only gains the words it doesn't have.
   - **Erase and overwrite current data**: each ticked part is replaced by the backup's; what you don't tick stays as it is.
2. Tap **Select file** and pick the backup. If it's password-protected, type the password and tap **Unlock** first. Dictate shows when and with which version it was made. A note that it was made with another version is normal after an update.
3. Choose **what to restore** and tap **Restore**.

If the backup was made without keys, restoring with **Erase and overwrite** removes the keys on this phone, including a Dictate Cloud recovery code, which can't be typed back in. Write the recovery code down first (see [Dictate Cloud](Dictate-Cloud#the-recovery-code)).

## Android's own backup

Separately, Android's backup (to your Google account, or when you move to a new phone) includes Dictate's settings with your API keys, your saved prompts, your imported layouts and themes, and your personal dictionary. Your dictation history, recordings and clipboard are never part of it. On Android 12 and newer, the Google-account backup only runs when it's end-to-end encrypted with your screen lock. For a complete copy, use **Back up data**.

## Privacy

Dictate has no ads, no analytics, no tracking and no crash-reporting services. The full details are in the [privacy policy](https://github.com/DevEmperor/DictateKeyboard/blob/main/PRIVACY_POLICY.md).

### Where your audio and text go

- **Your own provider:** your recordings go **directly from your phone to the provider you chose** (OpenAI, Groq, Gemini, your own server…). The developer runs no server in between and receives nothing. The provider's own privacy policy applies. Some are worth knowing: the free tier of Gemini may use your data to improve Google's products; SiliconFlow processes in mainland China; Scaleway and OVHcloud process in the EU; Soniox and OpenRouter offer EU regions you can choose in the app.
- **Rewording:** only **text** goes to your *rewording* provider, which is a separate choice. You can transcribe on the phone and still send text to a rewording provider, or to your own Ollama server.
- **On-device:** your audio never leaves the phone. The models are downloaded once from GitHub.
- **[Dictate Cloud](Dictate-Cloud#privacy)** (only if you buy credit): recordings and text pass through Dictate's server to Cloudflare's AI service and are not stored. Only numbers are kept, under a random ID without your name or e-mail.
- **A proxy** you set up under AI providers carries all of this traffic.
- **Other things that go online:** GIF searches go to KLIPY (only with your own key, only while you search). Dictionaries, speech and translation models and the community prompt library are plain downloads from GitHub. Credit purchases go through Google Play.
- **Never online:** what you type, scan text (recognised on the phone), and the [translation bar](Translation-bar) (translates on the phone).

Everything goes over encrypted connections, except a plain `http://` address you enter yourself for a server in your home network (the app warns you under the field).

### What stays on your phone

- **Recordings** are deleted after transcription. A failed or stopped dictation keeps its recording in the history, so you can send it again.
- **Dictation history** is on by default (50 entries, 30 days). Recordings are only kept if you switch on **Keep audio**. See [History & statistics](History-and-statistics).
- **Learned words**: the keyboard learns new words from your typing, never from dictation, pasted text, password fields or incognito. See [Typing & suggestions](Typing-and-suggestions#learning-new-words).
- **Clipboard history** is off by default. When it's on, it keeps working in incognito mode.
- **API keys, prompts and settings** stay in the app's private storage. Each key is only sent to its own provider.

### Password fields and incognito mode

Dictations into **password fields** and while **incognito mode** is on are not saved in the history, not kept for re-inserting, and nothing is learned from them. This holds for the keyboard, the [floating button](Floating-button) and Dictate's voice input. The one exception: when another app asks Android for speech recognition, Dictate can't tell what kind of field it is for, so that dictation is saved like any other.

Incognito mode turns on by itself when an app asks for it (private browser tabs, for example), or when you switch it on in the Smartbar. See [Utilities](Utilities#incognito-mode).

### Permissions

| Permission | Why |
|---|---|
| Microphone | Dictation. |
| Internet | Your providers, downloads. |
| Notifications | While the floating button records, while a speech model downloads and while the watch dictates through the phone; and crash reports. |
| Vibration | Haptic feedback. |
| Bluetooth (Android 11 and older) | Recording through a headset. |
| Google Play billing | Buying Dictate Cloud credit. |
| Accessibility service (optional) | Only for the [floating button](Floating-button#is-it-safe-what-the-accessibility-service-can-see), and only if you switch it on. |

Dictate doesn't ask for your contacts, photos, camera or location. Contact names and photos are only used when you pick them yourself in Android's own picker.

## About

**Settings → About**

- **Version**: tap to copy it, for example when you report a problem.
- **What's new**: takes any feature tour again.
- **More apps**: the developer's other apps for Wear OS watches: SayOVA, an AI voice assistant, and TunerToGo, an instrument tuner, each with a link to Google Play. A few days after the update, the Smartbar points there once for SayOVA; tap **×** and it doesn't come back.
- **Website**, **Changelog** (the release notes on GitHub), **Repository (GitHub)**.
- **Based on FlorisBoard**: Dictate is a fork of FlorisBoard by Patrick Goldinger and contributors.
- **Feedback & support**: sends an e-mail to the developer.
- **Privacy policy**, **Project license** (Apache 2.0), **Third-party licenses**, and **Data & model attributions** (the dictionaries, speech models and other data the app uses).
