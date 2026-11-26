Rewording sends text to an AI model together with an instruction, and puts the answer back into your text field. Prompt buttons like **Fix Grammar** or **Make Formal**, prompts that run automatically after every dictation, auto-formatting, the live prompt and the command word are all rewording.

**Transcription and rewording are two separate jobs.**

- **Transcription** turns your speech into text. It is done by your *transcription provider* (a cloud service, [Dictate Cloud](Dictate-Cloud) or the [on-device engine](On-device-transcription)), and it writes down what you said, nothing more.
- **Rewording** works on *text* and is done by your *rewording provider*, a text ("chat") AI model.

You pick the two separately under **Settings → Dictate → AI providers**, and they can be different services (see [Transcription providers](Transcription-providers)). Rewording always needs an online provider with a chat model: the on-device engine can transcribe offline, but it cannot reword. A self-hosted Ollama server works as a rewording provider.

The one exception is **snippets**: prompts written in `[square brackets]`. They insert fixed text, never call an AI, and work without any API key.

---

## Prompts on the keyboard

### The prompt row

<img src="images/rewording/keyboard-prompt-row.png" width="320" alt="The prompt row above the Smartbar">

By default your prompts sit in their own row above the Smartbar (**Prompt layout: Always-on row**). The row scrolls sideways.

- The first button, with the speaking-person icon, is the **[live prompt](#the-live-prompt)**.
- After it come your saved prompts, in the order of your prompt list.
- **Tap** a prompt to run it. **Long-press** a prompt to open it in the settings and edit it.

The row needs the Smartbar to be switched on (Settings → Smartbar).

### What a tap does

What a prompt does depends on its type:

| Prompt type | With text selected | With nothing selected |
|---|---|---|
| **Snippet** `[…]` | replaces the selection with the snippet text | inserts the snippet at the cursor |
| **Requires selection** on (e.g. Fix Grammar) | rewords the selection and replaces it | selects the **whole field** first, then rewords it, so you can see what gets replaced |
| **Requires selection** off (e.g. Fun Fact) | sends the instruction alone; the answer replaces the selection | inserts the answer at the cursor |

<img src="images/rewording/rewording-running.png" width="320" alt="Fix Grammar running"> <img src="images/rewording/rewording-done.png" width="320" alt="The corrected text">

While a prompt runs, the Smartbar shows its name with a spinning sparkle, and the microphone button turns into a **stop** button. Tapping stop cancels the request and leaves your field untouched.

If the provider fails, a message appears in the Smartbar; tap it to read the provider's own error text. A rewording can never empty your field: if the model answers with nothing, your text stays as it was.

### Prompts while you dictate (queued prompts)

<img src="images/rewording/queued-prompts.png" width="320" alt="Two prompts queued during a recording">

Tap prompts **while you are recording** and they are queued instead of run: the button gets a coloured outline. Tap a queued prompt again to remove it from the queue.

When the transcript is ready, the queued prompts run on it in the order you tapped them, and the result is inserted. Snippets are added to the end of the dictation. This works best with prompts that have **Requires selection** on (they rework the dictation) and with snippets (for example, a sign-off).

### The live prompt

<img src="images/rewording/live-prompt-recording.png" width="320" alt="The live prompt recording">

The live prompt lets you **speak** an instruction instead of picking a saved one.

1. Tap the speaking-person button. It lights up and the recording starts.
2. Say what you want, for example "make this more formal" or "write a short thank-you note for the flowers".
3. Tap the button (or the stop button) again.

What you said is not inserted. It is sent to the rewording model as the instruction:

- **With text selected**, the instruction is applied to the selection and the answer replaces it ("translate this to French").
- **With nothing selected**, the answer is inserted at the cursor ("what is the capital of Japan").

If no rewording provider with a key is set up, the recording is inserted as a normal dictation instead, with a short notice explaining why. If you only want to dictate, use the blue microphone button; the speaking-person button is the live prompt.

### The separate prompt panel

<img src="images/rewording/separate-panel-button.png" width="320" alt="The AI prompts button in the Smartbar"> <img src="images/rewording/prompt-panel.png" width="320" alt="The AI prompts panel">

If you would rather keep the extra row off the screen, set **Prompt layout** to **Separate panel**. The prompts then live in their own panel, opened with the magic-wand button **AI prompts** in the Smartbar (tap the arrow at the left of the Smartbar to see the buttons).

- The panel lists the live prompt and all saved prompts. Tap one to run it; the keyboard comes back.
- In this layout, when you **select text**, the Smartbar shows a strip of your saved prompts in place of the suggestions, so you can run one on the selection directly.
- Queuing prompts during a recording is only possible in the row layout.

---

## Managing your prompts

<img src="images/rewording/prompts-list.png" width="320" alt="The prompt list">

**Settings → Dictate → Rewording (AI) → Manage prompts.**

A fresh install starts with ten prompts, created in your phone's language: **Fix Grammar**, **Improve Writing**, **Make Formal**, **Make Friendly**, **Make Shorter**, **Translate to English** (these need a selection), **Inspiring Quote**, **Fun Fact** (these generate text), and two snippets, **Shrug** `[¯\_(ツ)_/¯]` and **Sign-off** `[Best regards,]`.

- **Tap** a prompt to edit it.
- **Long-press and drag** a prompt to move it. The order is the order on the keyboard, and the order in which automatic prompts run.
- The two small icons on the right of each row show whether the prompt **requires a selection** (select-all icon) and whether it **runs automatically** (circular arrows). They light up when that option is on.
- **Add prompt** creates a new one.
- The **⋮** menu at the top has **Export prompts** and **Import prompts** (see below).

Changes reach the keyboard immediately.

### The prompt editor

<img src="images/rewording/prompt-editor-new.png" width="320" alt="A new prompt"> <img src="images/rewording/prompt-editor-snippet.png" width="320" alt="Editing a snippet">

| Field | What it does |
|---|---|
| **Name** | The label on the keyboard button. |
| **Prompt** | The instruction for the AI, for example "Rewrite the text in a polite, professional tone." Text wrapped in square brackets, like `[Kind regards, Jannis]`, makes the prompt a **snippet**: the text between the brackets is inserted as it is, with no AI involved. |
| **Typing shortcut (optional)** | Only for snippets. See [Snippets and typing shortcuts](#snippets-and-typing-shortcuts). |
| **Requires selection** | On: the prompt works on the selected text (or the whole field if nothing is selected) and replaces it. Off: the instruction is sent on its own and the answer is inserted. Snippets cannot use this; automatic prompts always have it on. |
| **Apply automatically** | Runs the prompt on every dictation. See [Automatic prompts](#automatic-prompts). |
| **Reasoning** | How hard a "thinking" model thinks for this prompt. **Provider setting** uses the [Reasoning effort](Transcription-providers#the-provider-settings) of the rewording provider. **No thinking**, **Little thinking** and **Much thinking** ask for that much in the words the model knows: for a Mistral model, which knows only *none* and *high*, *Little thinking* becomes *high*. A model without such a setting is asked nothing. |
| **Share to community** | Suggests the prompt for the community library (see below). |

Long-press **Requires selection** or **Apply automatically** to see a short explanation. **Delete** (only when editing) removes the prompt immediately. Prompts have no icon setting: the keyboard picks the icon from the prompt's type.

### Snippets and typing shortcuts

A snippet is a prompt whose text is in square brackets. It inserts its text exactly as written: no AI, no internet, no cost, and it works even with rewording switched off.

Give a snippet a **typing shortcut** (for example `;sig` or `.addr`) and you can insert it by typing:

1. Type the shortcut as its own word.
2. Type a space, a punctuation mark or a new line. The shortcut is replaced by the snippet, and the character you typed stays after it.

Details:

- Upper and lower case do not matter for the shortcut. The snippet is inserted exactly as written.
- A shortcut is one word, up to 32 characters, and each one can only be used once.
- **One backspace** right after the expansion puts the shortcut back.
- It never fires in password fields, while text is selected, or on an Enter key that sends (Send, Search, Go, Done…), so a snippet can never be sent unread.
- Only snippets can have shortcuts, so typing can never start a paid AI request.

### Export and import

- **Export prompts** saves all prompts (with their options and shortcuts) to a file, `dictate_prompts.json` by default.
- **Import prompts** reads such a file and asks whether to **Replace** your prompts or **Add** the imported ones to them. Exports from the original Dictate app can be imported too.
- Prompts are also included in **Settings → Other → Back up**.

### The community library

<img src="images/rewording/community-library.png" width="320" alt="The community library">

At the top of the prompt list, **Browse community library** opens a collection of prompts shared by other users.

- Search by name, description or text, or filter by category (Editing, Tone, Length, Format, Translation, Fun, Tools, Coding, Social).
- **Add** copies a prompt to the end of your list. A check mark shows prompts you already have.
- Tap a prompt to see its full text before adding it.

The list is downloaded only when you open this screen, and the app keeps a copy for offline use.

**Sharing your own prompt:** in the prompt editor, tap **Share to community**, optionally pick a category and write a description, and tap **Open GitHub**. Your browser opens GitHub with the prompt filled in as a suggestion. You need a free GitHub account, and nothing is uploaded until you confirm there. Every suggestion is reviewed before it appears in the library. Your typing shortcut and reasoning setting are never shared.

---

## Automatic prompts

Turn on **Apply automatically** in a prompt and it runs on **every dictation**, before the text is inserted:

- Automatic prompts run in the order of your prompt list, each on the result of the previous one, after [auto-formatting](#auto-formatting).
- An automatic prompt always gets the dictation (its "Requires selection" is locked on).
- An automatic **snippet** is not sent anywhere: its text is added to the end of every dictation, which is handy for a fixed sign-off.
- They work with every transcription engine, including on-device. The rewording itself still needs an online rewording provider.

This is the right place for any rule that should apply to everything you dictate. For example, an automatic prompt like "Add missing punctuation and fix capitalisation at the start of sentences. Do not change any other word." fixes punctuation on every dictation.

If an automatic prompt fails, the text so far is inserted and a neutral notice says **Rewording failed – raw text inserted**. Tap it to see the provider's message.

Each automatic prompt is one more request to your provider per dictation, so it adds a moment of waiting and, with paid providers, a little cost.

The raw transcript is never lost: when a prompt changed your dictation, [History](History-and-statistics) keeps both the original and the result.

## Auto-formatting

**Settings → Dictate → Rewording (AI) → Auto-formatting** (off by default).

After each dictation, auto-formatting looks for **spoken formatting commands** and carries them out:

- "new paragraph", "line break" → a blank line
- "comma", "period", "question mark", "exclamation mark", "open quote", "close quote" → the punctuation mark
- "bullet", "next bullet", "number one" → a list
- "bold", "make this bold", "italic" → **bold** or _italic_ around the words you name
- spelling instructions like "Henri with an i"

When you did not speak a command, the text comes back exactly as you said it. Auto-formatting **does not** add missing punctuation, fix grammar or change your wording on its own. For that, use an [automatic prompt](#automatic-prompts).

The result is Markdown (`**bold**`, `_italic_`, `- list`). Apps that do not display Markdown show those characters as they are.

Auto-formatting only works while **Enable rewording** is on and a rewording provider is set up.

## The command word

**Settings → Dictate → Rewording (AI) → Command word** (off by default).

Choose a word, for example "Jarvis". A dictation that **starts** with that word becomes a [live prompt](#the-live-prompt): the word is removed and the rest is sent to the AI as an instruction.

- "Jarvis, make this more formal" rewrites the selected text.
- "Jarvis, what is the capital of Japan" writes the answer into the field.

The word only counts at the very start of a dictation and as a whole word. Capital letters and punctuation around it do not matter, and phrases like "hey Jarvis" work too. A dictation that is only the command word is inserted as normal text. Pick a word you rarely start a sentence with.

The command word works in every dictation on the phone: keyboard, [floating button](Floating-button), real-time and on-device. It does not work on the watch.

---

## Settings reference

<img src="images/rewording/rewording-screen.png" width="320" alt="The Rewording (AI) settings">

**Settings → Dictate → Rewording (AI)**

| Setting | Default | What it does |
|---|---|---|
| **Enable rewording** | on | The main switch. Off hides the prompt row and stops auto-formatting, automatic prompts and the command word. Typed snippet shortcuts keep working. |
| **Prompt layout** | Always-on row | **Always-on row**: prompts in an extra row above the keyboard. **Separate panel**: prompts in their own panel behind the magic-wand button. |
| **Manage prompts** | — | Opens the prompt list. |
| **Command word** | Off | A spoken trigger word, see [The command word](#the-command-word). The (i) button explains it. |
| **Auto-formatting** | off | Carries out spoken formatting commands, see [Auto-formatting](#auto-formatting). |
| **Rewording instruction** | Default | Extra guidance added to every prompt. **Default** tells the model to return only the result, in the language of your text. **None** adds nothing; **Custom** adds your own text, and that text also goes to auto-formatting, where it applies to every dictation (for example "Write numbers as digits."). |

<img src="images/rewording/prompt-layout-dialog.png" width="250" alt="Prompt layout"> <img src="images/rewording/rewording-instruction-dialog.png" width="250" alt="Rewording instruction">

How hard a "thinking" model thinks is set per provider: see **Reasoning effort** in [the provider settings](Transcription-providers#the-provider-settings).

About the **Default rewording instruction**: because it asks for an answer in the language of your text, a German "Fix Grammar" prompt used on an English text answers in English. A prompt that explicitly asks for a translation still translates.

### Which provider and model rewords

The rewording provider is chosen under **Settings → Dictate → AI providers → Rewording**. Its model is set in that provider's settings, field **Rewording model**. If the field is empty, the provider's default model is used, where the provider has one; where it has none, Dictate says *Choose a rewording model for …* and sends nothing. See [Transcription providers](Transcription-providers).

---

## Undoing a rewording

- **Before it arrives:** tap the stop button while it runs. Your text is left as it was.
- **After a prompt button:** use the **Undo** button in the Smartbar or the app's own undo. This works in apps that support undo.
- **After a dictation was reworded** (auto-formatting, automatic or queued prompts, live prompt): open the **History** panel from the Smartbar and **long-press** the entry marked "hold for original" to insert the raw transcript. Or open **Settings → Dictate → History**, where every entry shows the original and the result.
- **A snippet from a typing shortcut:** press backspace once, right after it was inserted.

## Good to know

- Every AI prompt, automatic prompt, auto-formatting pass and live prompt is a separate request to your rewording provider. Snippets are free.
- Rewording needs an internet connection, even when transcription runs on the phone.
- A "Requires selection" prompt with nothing selected rewrites the **whole field**. Dictate waits until the app has selected all of it and reads the whole text back. If the app does not hand it over, the prompt stops with "Couldn't read the whole text – select it first" and leaves the field as it was; select the text yourself and tap the prompt again.
- **Version 6.4.0 and older:** with nothing selected, a prompt saw only the text near the cursor (at most 256 characters before it and 128 after it) and still replaced the whole field, so the rest of a longer text was lost. Select the text yourself first there.
- The style example sentence under **Formatting & vocabulary** belongs to transcription, not to rewording. See [Custom words & mappings](Custom-words-and-mappings).
