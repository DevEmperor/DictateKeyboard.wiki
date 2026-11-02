Speech models get most words right, but names, brands and technical terms are where they stumble. Dictate has three tools for that, all under **Settings → Dictate → Formatting & vocabulary**:

| Tool | How it works | Best for |
|---|---|---|
| **Custom words** | a list of words sent to the speech model as a spelling hint | a short list of names and terms |
| **Custom mappings** | exact find-and-replace rules applied to every transcript | words that keep coming out wrong, long vocabularies |
| **Punctuation & style** | an example sentence that nudges punctuation and capitals | leave it on *Default* |

<img src="images/vocabulary/formatting-screen.png" width="300" alt="Formatting & vocabulary">

## Custom words

<img src="images/vocabulary/custom-words-editor.png" width="320" alt="The custom words editor">

Type the words, separated by commas or new lines: names, product names, terms from your field. They are sent along with every dictation, so the speech model knows how to spell them.

- The count below the field shows how much room the list takes. Speech models only read a limited amount of this context, about **192 tokens**; the counter estimates how many your list uses. Above that, the text turns red: the rest of the list is still sent but ignored. For long vocabularies, use **custom mappings** instead.
- **Import** reads a text file with one word per line (or comma-separated). You can also add the imported words to your [personal dictionary](Typing-and-suggestions) for typing, which has no length limit.
- **Export** saves the list as `dictate_words.txt`.
- A word on the list can occasionally show up in a transcript although you didn't say it, because the model sees it as context.
- The list is a hint, not a rule, and models follow it to different degrees. A name that sounds like a common one tends to keep the common spelling: OpenAI's **gpt-transcribe** writes *Marion* when it hears it, even with *Mareon* on the list (tested November 2026). For such a word, add a mapping `Marion` → `Mareon`.
- The **on-device engine does not use custom words** (nor the style sentence). Use custom mappings with on-device transcription.
- With **real-time transcription** on, the list is not sent either. **Deepgram, AssemblyAI and ElevenLabs** don't receive it at all, and OpenRouter discards it (see [which provider can do what](Transcription-providers#which-provider-can-do-what)). Custom mappings still apply in all of these cases.

## Custom mappings

<img src="images/vocabulary/mappings-empty.png" width="300" alt="Custom mappings"> <img src="images/vocabulary/mapping-editor.png" width="300" alt="A mapping">

A mapping replaces one word or phrase with another in every transcript, for example `github` → `GitHub` or `dictate key board` → `Dictate Keyboard`. Mappings are exact, cost nothing, work offline and with every engine, including on-device.

**Add mapping** opens the editor:

- **Replace**: what the transcript says.
- **With**: what you want instead. Leave it empty to delete the match.
- **Whole word only** (on): only replaces standalone words, not matches inside longer words. Turn it off for Chinese or Japanese text, which has no spaces between words.
- **Match case** (off): only replaces when upper and lower case match exactly.

Mappings run last, right before the text is inserted, after any rewording. The **⋮** menu imports and exports them as a file with one rule per line: the heard text, a tab, the replacement.

## Punctuation & style

**Punctuation & style** sends a short example sentence in your dictation language with every transcription, for example "Hello. Thank you very much." Seeing a well-punctuated sentence nudges the speech model towards proper capitals and punctuation.

- **Default**: the example sentence for your active language. The (i) button shows it. With *Detect automatically*, no sentence is sent, because the language isn't known.
- **None**: nothing is sent.
- **Custom**: your own example text.

This is an example, not an instruction: the model doesn't "obey" it. A rule that must apply to every dictation (for example "always add punctuation") belongs in an [automatic prompt](Rewording-and-prompts#automatic-prompts). The on-device engine ignores this setting.
