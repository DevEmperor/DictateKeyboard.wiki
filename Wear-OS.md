Dictate has a companion app for **Wear OS 3 and newer** watches: a real watch keyboard that lets you dictate replies and notes on your wrist, with your phone's provider and prompts.

## Installing

On the phone, open **Settings → Dictate → Wear OS → Install Dictate on your watch**. It opens the Play Store; pick your watch as the target device. Older Galaxy watches running Tizen can't run it.

Then, on the watch, open **Dictate** and follow its **Setup** section: allow the microphone and enable the **Dictate (Wear)** keyboard.

## Settings on the phone

<img src="images/wear/wear-screen.png" width="320" alt="Wear OS settings on the phone">

| Setting | Default | What it does |
|---|---|---|
| **Sync key to watch** | on | Sends your API key to the watch, so it can dictate without the phone nearby. Off: the key never leaves the phone, and the watch only dictates through the phone. |
| **Auto-reword watch dictations** | on | Runs your auto-formatting and automatic prompts on watch dictations, like on the phone. |

Both switches also exist on the watch and stay in sync.

## Through the phone or on its own

The watch decides by itself for each dictation:

- **Phone nearby:** the watch sends the recording to the phone, the phone transcribes it with its own provider (on-device models included) and rewords it if enabled, then sends the text back. A short notification on the phone shows it is working.
- **No phone:** the watch calls your provider directly with the synced key. This needs Wi-Fi or mobile data on the watch.

The watch also receives your provider and model, language, custom words, rewording setup, accent colour and haptic feedback from the phone.

## The watch keyboard

- The **voice page** has a big round button: tap to record (with timer, waveform, cancel and pause), tap again to stop. The text is typed into the field.
- In fields with an action (send, search, done), the keyboard first shows the text and turns the big button into that action, so you can check it before it goes out. With **Auto-send** on (watch settings), it sends right away.
- Swipe to the **numbers** page or the **emoji** page.
- If something fails, the button turns into **Send again** and keeps the recording.

The watch app's own settings screen has a **Try dictation** button, which works even before the keyboard is set up.

## Good to know

- Watch dictations don't appear in the phone's History or Statistics.
- A watch that is only connected by Bluetooth can't reach a provider on its own when the phone is away.
- If the phone uses the on-device engine, the watch can only dictate through the phone.
