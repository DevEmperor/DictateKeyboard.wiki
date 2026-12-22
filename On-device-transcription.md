The on-device engine transcribes on your phone. No audio leaves the device, no API key is needed, and it works without any connection. You download a model once; after that, dictation is free and private.

## Setting it up

<img src="images/providers/ondevice-dialog.png" width="300" alt="The on-device dialog"> <img src="images/providers/ondevice-dialog-2.png" width="300" alt="More models">

1. Open **Settings → Dictate → AI providers → On-device (offline)**.
2. Tap the download icon next to a model. The download continues in the background, even if you leave the app.
3. Tap **OK**. If no other provider is set up yet, Dictate transcribes on-device as soon as the model has arrived, and you're done.
4. If you already use another provider, Dictate keeps it. To switch, pick **On-device (offline)** under **Transcription**, or as the **Fallback** (see [Transcription providers](Transcription-providers#choosing-the-transcription-provider-and-a-fallback)).

A freshly downloaded model is selected automatically. You can keep one normal model and one **live** model selected at the same time.

## Which model?

| Model | Languages | Size | Notes |
|---|---|---|---|
| **Parakeet TDT 110M** | English | 137 MB | Fast, writes punctuation. A good first choice for English. |
| **Canary 180M Flash** | English, German, French, Spanish | 208 MB | Needs to know the language: pick it in [Dictation languages](Dictation-languages). With *Detect automatically* it assumes English. |
| **Fluid Speech Pro** | 25 European languages | 729 MB | The most accurate model for most of Europe: about a fifth fewer mistakes than Parakeet Ultra, and only slightly slower on a phone. Now and then it writes a number out in words. |
| **Parakeet Ultra** | 25 European languages | 671 MB | Strong all-rounder for Europe, a little smaller and faster. |
| **Cohere Transcribe 2 Nano** | English, German, French, Spanish, Italian, Portuguese, Dutch, Japanese, Korean, Vietnamese | 517 MB | The most accurate offline model for English, German, Japanese, Korean and Vietnamese, and as fast as Fluid Speech Pro once loaded; loading takes about twice as long. Leaves out "um", "uh" and stutters. Needs to know the language: pick it in [Dictation languages](Dictation-languages). With *Detect automatically* it assumes English. |
| **FastConformer German** | German | 137 MB | Small and quick; punctuation limited to `. , ?`. |
| **SenseVoice Small** | Chinese, Cantonese, English, Japanese, Korean | 240 MB | The best offline choice for Chinese and Cantonese, and smaller than Cohere Transcribe 2 Nano for Japanese and Korean. |
| **Dolphin Base** | 40 Asian and Eastern languages | 105 MB | Not for English. |
| **GigaAM v4** | Russian, English | 247 MB | The best offline choice for Russian: a quarter fewer mistakes than GigaAM v3, which it replaces. Writes punctuation and capitals in both languages. If you have GigaAM v3, it keeps working; download v4 and delete v3 when you like. |
| **Parakeet German (primeline)** | German | 671 MB | A German fine-tune of Parakeet. |
| **Whisper** (Tiny, Base, Small, also English-only versions) | 99 languages | 104–376 MB | Detects the language by itself. Slower: it always works through a 30-second window, even for a short sentence. |
| **Kroko** (live) | English, German, French, Spanish, Italian, Dutch, Portuguese, Swedish, Turkish, Hebrew | 71–156 MB | Types while you speak. Needs **Real-time transcription** on (see [Realtime & live preview](Realtime-and-live-preview)). |

<img src="images/providers/whisper-family.png" width="300" alt="The Whisper models">

Tap a family row (Whisper, Kroko) to see its versions. Bigger models are more accurate and slower. On older phones, start with a small one.

## Settings in the dialog

- **Hold send while recording — or stop while it uploads — to use this model instead of the cloud.** With this ticked, you can choose on-device per dictation: hold the send button while recording, or tap stop while a cloud transcription uploads, and this recording is transcribed on the phone instead.
- **Unload idle model after … min** (default 5): frees the memory when you haven't dictated for a while. Dictate loads the model again as soon as you start the next recording, so it is usually ready by the time you stop; only a dictation shorter than the loading waits for the rest of it. You can see which it is: next to *Transcribing…*, the phone icon stays grey while the model is still loading and turns to your accent colour once it is in memory. At 0, the model stays loaded until Android needs the memory.

## Good to know

- Long recordings are cut at pauses into pieces the model can handle. Where a piece ends, a comma or capital letter can occasionally go missing.
- **Custom words** and the **Punctuation & style** example are ignored on-device. Use [custom mappings](Custom-words-and-mappings#custom-mappings) instead: they work with every engine.
- **Speed up audio** is not used on-device; there is nothing to pay for.
- [Rewording](Rewording-and-prompts) still needs an online provider. You can transcribe on the phone and send only the text for rewording.
- If no model is downloaded, dictating with On-device shows **No on-device model downloaded**.
- Models are downloaded from the project's GitHub releases and checked before use. Delete a model with its trash icon to free the space.
