The suggestion strip above the keys offers words as you type, fixes typos, and learns the names and terms you use. This page explains how it works and every setting under **Settings → Typing**.

## The suggestion strip

<img src="images/typing/autocorrect-strip.png" width="320" alt="A typo with its correction"> <img src="images/typing/autocorrect-done.png" width="320" alt="Corrected, with next-word suggestions">

- **Tap** a word to use it. A space is added right away; if you then type a punctuation mark, the space moves behind it.
- A word in **bold, in the accent colour** is the correction that will be applied when you press space or a punctuation mark.
- *Italic* words come from your own vocabulary: words the keyboard learned from you, and word pairs you often type.
- What you typed always stays at the **left** of the strip, so you can keep your own spelling with one tap.
- **Long-press** a word to add it to your personal dictionary. Long-press an *italic* (learned) word to make the keyboard forget it.
- After a finished word, the strip suggests likely **next words**.

## Autocorrect

When you finish a word with space or a punctuation mark, an obvious typo is fixed. The keyboard looks at where your fingers actually landed on the keys, how common the words are, and the word before.

- **One backspace** right after a correction brings back exactly what you typed. Undo the same correction twice and the keyboard learns your word.
- **Enter** never applies a correction, so a message is never changed in the moment you send it.
- These are never corrected: words in your personal dictionary, imported contact names, words with digits (`top10`, `5km`), e-mail and web addresses, and, with **Multilingual typing** on, words from your other keyboard languages.
- Accents and umlauts you leave out are restored where the word is clear: German "fur" → "für", French "hote" → "hôte", "jaime" → "j'aime", Polish "bedzie" → "będzie". Your own spelling stays tappable at the left.

## Learning new words

The keyboard learns names and terms that no dictionary knows, step by step:

1. Typed once: **noticed**, nothing changes yet.
2. Typed a second time: **suggested** in the strip, in italics.
3. Typed a third time: **added to your dictionary**. From then on autocorrect leaves it alone, and you can glide-type it.

It only learns words you typed key by key: not dictated, glided or pasted text, nothing in incognito mode or password fields. A word that looks like a typo of a known word isn't learned. Everything stays on your phone. E-mail addresses and web addresses are learned whole.

<img src="images/typing/learned-words.png" width="300" alt="Learned words">

**Settings → Typing → User dictionaries → Learned words** shows what was learned, sorted into these three stages. You can add a word to the dictionary right away, or make the keyboard forget it.

## Settings

<img src="images/typing/typing-1.png" width="250" alt="Typing settings"> <img src="images/typing/typing-2.png" width="250" alt="Typing settings, continued"> <img src="images/typing/typing-3.png" width="250" alt="Typing settings, Spelling">

**Settings → Typing**

**Suggestions**

| Setting | Default | What it does |
|---|---|---|
| **Display suggestions** | on | The main switch for word suggestions, autocorrect and learning. |
| **Auto-correct** | on | Fixes typos when you type a space. Off: fixes are only offered, never applied. |
| **Auto-correct strength** | Balanced | **Cautious**: only obvious slips. **Balanced**: everyday typos, including the key next to the right one. **Aggressive**: also words further off, and now and then one you meant. |
| **Multilingual typing** | off | Words from all your keyboard languages count as correct and aren't corrected. Suggestions still come from the active language. |
| **Next-word suggestions** | on | Suggests likely next words after a finished word. |
| **Ignore apps that turn suggestions off** | off | Some apps switch suggestions off for ordinary text fields. Turn this on to get them anyway (never in password fields). |
| **Inline calculator** | on | Type a sum like `12 * 4` and the answer appears in the strip. See [Utilities](Utilities#inline-calculator). |
| **System autofill suggestions** | on | Lets password managers and other autofill services show their suggestions in the Smartbar (Android 11 and newer). |
| **Incognito mode** | Dynamically on/off | Incognito means: nothing is learned and nothing is recorded. **Dynamically** turns on when an app asks for it (private browser tabs, for example) or when you switch it on in the Smartbar. **Force on** / **Force off** fix it. |

<img src="images/typing/autocorrect-strength.png" width="300" alt="Auto-correct strength">

**Corrections**

| Setting | Default | What it does |
|---|---|---|
| **Auto-capitalization** | on | Capitals at the start of sentences. In English, a lone "i" becomes "I"; in German, nouns get their capital. |
| **Auto-space after punctuation** | off | Adds a space after a punctuation mark. Experimental. |
| **Tighten punctuation** | off | Removes a space typed before `. , ? !`. |
| **Remember caps lock state** | off | Caps lock stays on when you move to another field. |
| **Double-tap spacebar** | on, Sentence ending | What a double tap on space types: **Sentence ending** (a full stop, or the danda in Hindi), **Comma**, **New line** or **Slash**. |

**Spelling**

This is Android's spell checker: the red underlines in text fields. Choose Dictate as the spell checker in Android's settings (tap the card) and pick whether it follows your **keyboard languages** or your **system languages**.

## Dictionaries

<img src="images/typing/user-dictionaries.png" width="300" alt="User dictionaries">

**Settings → Typing → User dictionaries**

- **Internal user dictionary**: Dictate's own personal dictionary. Words you add by long-press, learned words and imported names end up here, and it's included in backups. Words in it are never autocorrected and can be glide-typed.
- **System user dictionary**: Android's own personal dictionary, used as well.
- **Learn words as you type**: switches learning on or off.

In **Manage internal user dictionary** you can add, edit and delete words. A word can have a **shortcut**: type the shortcut and the full word appears first in the strip (for example `mail` → your e-mail address). The **⋮** menu imports and exports the dictionary, adds a name from your contacts (only the contact you pick is read; no contacts permission needed), or imports names from a contacts file (`.vcf`).

For whole phrases, use a [snippet](Rewording-and-prompts#snippets-and-typing-shortcuts) instead: the dictionary holds single words only.

## Languages and word lists

Suggestions, autocorrect, spell checking and glide typing need a word list for the language. English and German are built in; about 40 more languages download theirs when you add them (see [Layouts & languages](Layouts-and-languages)). A language without a word list has no suggestions; there is no English stand-in.

## Good to know

- E-mail addresses are treated as one word. After you type a new address, it appears whole at the left of the strip: long-press it to save it. Typing its first letters later offers it.
- Words joined by hyphens in normal text are separate words for the keyboard. Save one with a shortcut if you need it often.
- Turning **Display suggestions** off also stops learning.
