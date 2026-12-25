Dictate does not run its own speech service. It sends your recording to a provider **you** choose: a cloud service with your own API key, [Dictate Cloud](Dictate-Cloud) (prepaid credit, no key), your own server, or the [on-device engine](On-device-transcription) that needs no internet at all. You pay the provider directly at its prices; several have free tiers.

Everything is set up under **Settings → Dictate → AI providers**.

<img src="images/providers/providers-screen.png" width="320" alt="The AI providers screen">

## The AI providers screen

**Active providers**

- **Transcription**: the provider that turns your speech into text.
- **Rewording**: the provider that runs your [prompts](Rewording-and-prompts). It can be a different service.

**Configure providers** lists the providers you have set up, plus *On-device (offline)* and *Dictate Cloud*, which are always there. The small icons on the right show each provider's job: a **microphone** for transcription, a **robot** for rewording, a **detour arrow** for the fallback. Tap a provider to edit it; **Add a provider** shows all the others.

**Network** holds the **Proxy** and the **Request timeout** (see [below](#network-settings)).

## Choosing the transcription provider and a fallback

<img src="images/providers/transcription-dialog.png" width="300" alt="The Transcription dialog"> <img src="images/providers/rewording-dialog.png" width="300" alt="The Rewording dialog">

Tap **Transcription** to pick from the providers you have set up. Below the list is the **Fallback**:

- **Fallback** names a second provider that takes over a dictation when your main provider **can't be reached**: you are offline, the server is down, or the address doesn't answer.
- A provider that was reached but is slow or returns an error keeps the dictation. Sending the same audio somewhere else would mean paying twice.
- With **On-device (offline)** as the fallback, the phone also takes over when the connection drops during the upload or the request times out. That makes dictation work in places with no signal at all.
- While a fallback is set, Dictate gives the main provider only 4 seconds to answer the connection, so the switch is quick. A small **detour icon** in the Smartbar shows when the fallback is working.
- When On-device is your main provider, there is nothing to fall back from, and the Fallback field is hidden.
- The fallback covers dictations from the keyboard, long-form and the floating button. It does not cover [transcribing files](Transcribe-files) and the watch.

**Rewording** picks the provider for prompts and auto-formatting. Only providers that can reword are listed.

You can also switch the transcription provider from the keyboard: the Smartbar action **Transcription provider** (in the overflow menu, ⋯) opens the same list. **Settings → Keyboard → Spacebar label → Transcription provider** shows the active provider's name on the space bar.

## Adding a provider

<img src="images/providers/add-provider.png" width="320" alt="Add a provider">

**Add a provider** lists every provider you haven't set up yet. Search by name, or filter with the chips:

- **Transcription**, **Rewording**, **Real-time transcription**: what the provider can do.
- **EU**: providers that keep data in the EU by default (Mistral AI, Scaleway, OVHcloud) or offer an EU region (OpenRouter, Soniox).

At the bottom, **Add your own server** connects any OpenAI-compatible endpoint, for example a speech server on your own computer. See [Your own server](#your-own-server).

## The provider settings

<img src="images/providers/openai-dialog.png" width="320" alt="A provider's settings">

Tap a provider to open its settings. Only the fields that apply to that provider are shown:

| Field | What it does |
|---|---|
| **Key icon** (top right) | Opens the provider's own page for creating an API key. |
| **Region** | Soniox (United States, European Union, Japan, India), OpenRouter (Worldwide, European Union) and SiliconFlow (China (mainland), Worldwide). A Soniox key belongs to its region: after switching, enter a key from that region. SiliconFlow's worldwide host (siliconflow.com) offers no transcription, so there it can only reword. |
| **Base URL** | For your own servers, Ollama and Azure. An address starting with `http://` shows a warning: the key and your recordings travel unencrypted. |
| **API key** | The key from the provider. The eye icon shows it. |
| **Test connection** | Checks the key and the address with one request. It does not test transcription. |
| **Test transcription** | Sends a two-second test recording and shows what came back. This proves that dictation works; the provider bills this one tiny request. |
| **Transcription model** | The speech model. Empty = the provider's default, which can change with app updates. The magnifier opens a list of the provider's models; you can also type any model name. |
| **Transcription reasoning effort** | Only when a Gemini chat model (such as *gemini-3.8-flash*) transcribes: how much it may think before it writes. Empty = the model's own default; for *gemini-4-carbon* Dictate sends *No thinking*, which made no difference to its transcripts there and cut its longest waits. With less thinking the Flash models answer two to three times sooner and recognise the same words, but they sometimes **act on a dictation that reads like a request** instead of writing it down: "What is the capital of France?" can come back as "Paris" (measured in November 2026). Choose it if speed matters more to you. With **Single-call multimodal** on, the one model uses the **Reasoning effort** below instead. |
| **Real-time model** | The model for [real-time transcription](Realtime-and-live-preview). |
| **Rewording model** | The text model for prompts. Empty = the provider's default. **Mistral AI, xAI, Together AI, DeepInfra, DeepSeek, Ollama and your own servers have no default here; choose a model for them.** The field says *required* for those, and a rewording without a model shows *Choose a rewording model for …* instead of being sent. |
| **Reasoning effort** | For "thinking" models only: how much the rewording model may think before answering. The list offers only the values that model accepts (checked by Dictate in November 2026), for example *No thinking, Low, Medium, High, Extra high* for GPT-6 Luna. The first entry sends nothing, so the provider decides; where Dictate itself asks for less, it says so, as in *No thinking (default)*. For a model Dictate doesn't know, you type the value. Hidden for models that have no such setting. More thinking is slower and costs more. Each [prompt](Rewording-and-prompts#the-prompt-editor) can ask for more or less. With **Single-call multimodal** on, it also sets the one request that transcribes and formats. |
| **Single-call multimodal** | One audio-capable chat model transcribes and formats in a single request. Only for models that accept audio; a pure speech model fails with this switch on. |
| **Wake up early** (own servers) | Pings the server as soon as a recording starts, so a sleeping machine has time to wake up. |
| **Trust user certificates** | Trusts certificates you installed yourself, for servers behind a private certificate authority. |
| **Client certificate** | For a server that asks the app to identify itself with a certificate (mutual TLS), for example one behind Cloudflare Access. Tap it to pick a certificate installed on the phone (*Settings → Security → Encryption & credentials → Install a certificate → VPN & app user certificate*); Android asks once whether Dictate may use it. Only the certificate's name is stored in Dictate. The watch's own requests don't use it. |

When a test fails, the message says what is wrong in plain words (wrong key, no quota, server unreachable…) followed by the provider's own error.

<img src="images/providers/reasoning-effort-dialog.png" width="250" alt="Reasoning effort for GPT-6 Luna">

About **Reasoning effort**: it sits with the provider because every model names its values differently: Mistral knows only *No thinking* and *High*, OpenAI's GPT-6 Sol has no *No thinking* at all. It applies to every rewording, also to prompts on a [shared recording](Transcribe-files) and to dictations from your [watch](Wear-OS). If a provider still refuses a value, Dictate asks again with the nearest value the provider names, or without the setting. Until November 2026 this was a single setting under **Rewording (AI)**; the update moves it into each provider, with the nearest value its rewording model accepts.

## Which provider can do what

| Provider | Transcription | Real-time | Rewording | Notes |
|---|---|---|---|---|
| **Dictate Cloud** | ✓ | – | ✓ | Prepaid credit instead of a key. See [Dictate Cloud](Dictate-Cloud). |
| **OpenAI** | ✓ | ✓ | ✓ | |
| **Groq** | ✓ | – | ✓ | Fast Whisper models. |
| **OpenRouter** | ✓ | – | ✓ | Many models behind one key; EU region available. With *deepgram/nova-3* through OpenRouter, set your language: it does not detect it there, and it gets no custom words (November 2026). Cohere's *cohere/transcribe-2* and *-nano* are among the cheapest (about $0.09 and $0.03 an hour, December 2026) and detect the language themselves; they take no custom words, and Dictate asks them to leave out "um" and "uh". |
| **Google Gemini** | ✓ | ✓ | ✓ | The default *gemini-3.5-transcribe* is a speech model that tidies up as it writes: it drops fillers and keeps only the corrected version when you correct yourself. It also takes "ignore" or "forget what I said" as such a correction and leaves out what came before: "Ignore my last message, I meant Friday." comes out as "I meant Friday." (seen in English, November 2026). Real-time transcription (*gemini-3.5-transcribe-live*) tidies up the same way. Since 17 November 2026 it also carries out instructions you say during a dictation: "Make it sound more formal" rewrites everything said before it, "Delete the last sentence" removes it (each was obeyed every time in a test). So a sentence you dictate that sounds like such an instruction may change the text instead of being written down. Its chat models transcribe too: the Flash ones quickly, *gemini-4-carbon* and *gemini-4-argon* take about 5 seconds even for a short dictation. Thinking on *High* can take minutes. |
| **Anthropic (Claude)** | – | – | ✓ | Rewording only. |
| **Together AI**, **DeepInfra**, **DeepSeek** | – | – | ✓ | Rewording only; choose a model. |
| **Mistral AI** | ✓ | – | ✓ | EU-hosted. Real-time is switched off. |
| **Soniox** | ✓ | ✓ | – | Regions US, EU, Japan, India. |
| **ElevenLabs Scribe** | ✓ | ✓ | – | Uses Scribe v3 (*scribe_v3*, in real time *scribe_v3_live*), released in November 2026 at the price of v2. Scribe v2 stays selectable. |
| **Deepgram** | ✓ | ✓ | – | |
| **AssemblyAI** | ✓ | ✓ | – | Uses *assemblyai-stt-3-7* for recordings and *assemblyai-stt-3-7-realtime* in real time, AssemblyAI's newest models since December 2026 ($0.21 and $0.30 per hour of audio). Fillers and false starts are taken out, as before. Accounts that chose Universal-3.5 Pro or Universal-3 Pro keep them until AssemblyAI switches them off; the Universal-Streaming models end on 1 February 2027, and Dictate tells you beforehand. The transcription model *dictation* returns the text in one quick request (under a second for a short dictation) and takes out fillers, false starts and self-corrections ("Send it to Mark, no wait, send it to Lisa." → "Send it to Lisa."). It costs about three times the default model ($0.62 against $0.21 per hour of audio, November 2026). Recordings over 20 minutes and AMR files go to the default model instead. |
| **Azure Speech** | ✓ | – | – | MAI-Transcribe, only in six Azure regions (named in the dialog). |
| **xAI (Grok)** | ✓ | ✓ | ✓ | |
| **SiliconFlow** | ✓ | – | ✓ | Reachable from mainland China. Transcription only in the China region; the worldwide host had none left in November 2026. |
| **Scaleway**, **OVHcloud** | ✓ | – | ✓ | EU-hosted. Scaleway needs a payment method on file before it answers. |
| **Ollama** | – | – | ✓ | Your own server; no key. Rewording only. |
| **Your own server** | ✓ | optional | ✓ | Any OpenAI-compatible endpoint. |
| **On-device (offline)** | ✓ | with live models | – | See [On-device transcription](On-device-transcription). |

Custom words reach every online provider, as a hint or as a list of terms; Deepgram, AssemblyAI and ElevenLabs charge a little extra for them. The on-device engine ignores them. See [Custom words & mappings](Custom-words-and-mappings).

## Your own server

Dictate speaks the plain OpenAI API, so any server that does the same can do the transcribing or rewording: [Speaches](https://github.com/speaches-ai/speaches), faster-whisper-server, the server that comes with `whisper.cpp`, vLLM, or one you wrote yourself.

1. Open **Settings → AI providers → Add your own server**.
2. **Base URL**: the address of the server including the trailing `/v1/`, for example `http://192.168.1.20:8000/v1/`. Dictate appends `audio/transcriptions` and `chat/completions` to it. Plain `http://` is fine in your own network.
3. **API key**: leave it empty if the server doesn't ask for one. No `Authorization` header is sent then.
4. **Transcription model**: pick one from the server's `/v1/models`, or type the model id by hand if the server has no such list.
5. Choose the server for transcription, for rewording, or for both.

Good to know:

- `localhost` means the phone, not the computer the server runs on. Use the computer's address in your network.
- If the server also speaks the OpenAI *realtime* protocol under `/v1/realtime`, switch on **Real-time streaming** in the same editor to see the text while you speak.
- If the server sleeps between jobs or unloads its model, switch on **Wake up early**. Dictate then sends an empty `/models` request as soon as it knows it will need the server, so it can start up while you are still talking.
- **Ollama** has no transcription endpoint, so it can only reword. Run a speech server next to it, or transcribe [on the phone](On-device-transcription).
- A second provider as **fallback** takes over when the server can't be reached, for example when you are not at home.

## Network settings

| Setting | Default | What it does |
|---|---|---|
| **Proxy** | Off | Sends provider requests through an HTTP or SOCKS5 proxy (host, port, and for HTTP optionally a username and password): transcription, real-time streams, rewording, model lists and the connection test. |
| **Request timeout** | 120 s | How long a request may go without an answer (30 to 600 seconds). Raise it for a slow server of your own. Transcribing files always gets at least 5 minutes. |

Failed requests are retried up to three times, three seconds apart, while the timeout allows. A refusal from the provider, such as a wrong key, is not retried.

## Tips

- **Test transcription** is the quickest way to know a new provider works for dictation.
- *Choose a rewording model for …* means the rewording provider has no default model of its own: pick one in its **Rewording model** field.
- *Model not available for this key* means the key works but may not use that model, for example an OpenAI project that only allows certain models. Choose another model, or allow this one in the provider's project settings.
- To keep your recordings on the phone and still use AI prompts, combine **On-device** for transcription with any online provider for rewording.
