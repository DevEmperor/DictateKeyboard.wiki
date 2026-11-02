## Glide typing

Glide typing lets you type a word by sliding your finger through its letters without lifting it.

**Turn it on:** **Settings → Gestures → Enable glide typing** (off by default).

**Use it:** put your finger on the first letter, slide through the others, and lift at the last one. The best word is inserted; other candidates stay in the strip, so tap one to take it instead. **Backspace** right after a glided word deletes the whole word.

- It works on the letters page, for languages with a word list. Not in password fields, and not while TalkBack is on.
- It knows the language's words plus your personal dictionary (words you added, imported names, and learned words that reached your dictionary).
- **Accented letters:** a letter with its own key (ä on a German keyboard) is glided through that key. A letter that only exists in a long-press popup can be glided through its base letter (Hungarian ő through o).
- It uses the active language only, also with multilingual typing on.

| Setting | Default | What it does |
|---|---|---|
| **Show glide trail** | on | Draws the path of your finger. |
| **Glide trail fade time** | 200 ms | How quickly the trail fades after the word. |
| **Show preview while glide typing** | on | Shows the current best word in the strip while you glide. |
| **Preview refresh delay** | 150 ms | How often that preview is updated. |
| **Always delete word** | on | Backspace right after a glide deletes the whole word. |

## Gestures

<img src="images/typing/gestures-1.png" width="300" alt="Gesture settings"> <img src="images/typing/gestures-2.png" width="300" alt="More gesture settings">

**Settings → Gestures**

**Swipes on the letter keys** (only while glide typing is off, because then a swipe over the letters is a glide):

| Swipe | Default |
|---|---|
| **Swipe up** | Shift |
| **Swipe down** | Hide keyboard |
| **Swipe left** | No action |
| **Swipe right** | No action |

**Swipes on the space bar:**

| Gesture | Default |
|---|---|
| **Space bar swipe up / down / left / right** | Move the cursor |
| **Space bar long press** | Show input method picker |

With the defaults, the space bar works like a **trackpad**: hold it and slide, and the cursor follows in every direction.

Every gesture can be set to one of these actions: no action, switch keyboard page (letters/symbols/numbers), delete the word before the cursor, hide the keyboard, insert a space, move the cursor (up, down, left, right, line start/end, page start/end), Shift, undo, redo, open the clipboard, open the text editing panel, open the emoji panel, show the keyboard picker, switch to the previous or next language, **switch to the previous keyboard**, show or hide the Smartbar, or one-handed mode.

**Tip:** if you switch between Dictate and another keyboard, set **Space bar long press** to **Switch to previous keyboard**. A long press on space then jumps straight back, without a dialog.

**Other gestures**

| Setting | Default | What it does |
|---|---|---|
| **Hold to peek at a layer** | on | Hold `?123`, slide onto a symbol and let go: the symbol is typed and the letters come back. A plain tap still switches pages. |
| **Delete key swipe left** | Delete characters precisely | Slide left from the delete key to select characters (or words) as you move, and delete them when you let go. Other options select instead of deleting, or delete one word. |
| **Delete key long press** | Delete character before cursor | What holding delete repeats: characters or whole words. |
| **Swipe velocity threshold** | 1900 dp/s | How fast a very short swipe must be to count. Best left as it is. |
| **Swipe distance threshold** | 32 dp | How far a swipe must travel. It also sets how far the space-bar trackpad moves per character. |

The two thresholds don't affect glide typing.
