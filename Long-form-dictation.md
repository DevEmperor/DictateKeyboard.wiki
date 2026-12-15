Long-form dictation is for speaking at length: notes, letters, reports. Instead of transcribing one long recording at the end, Dictate cuts the recording into parts and transcribes each part in the background while you keep talking. When you stop, only the last part is still missing, so the waiting time stays short however long you spoke.

## Turning it on

<img src="images/dictation/longform-dialog.png" width="300" alt="The long-form dialog">

**Settings → Dictate → Recording → Long-form dictation**

- **Off**: transcribe once at the end (the default).
- **Next button**: you decide where a part ends, with the **Next** button.
- **Smart auto-split**: Dictate cuts by itself at pauses. The Next button is still there.

With **Smart auto-split** two more options appear:

- **Pause length** (2 to 8 seconds, default 3): a part ends after a pause this long.
- **Smart Turn segmentation**: an additional on-device model (about 8 MB, downloaded when you tick the box) checks whether your thought is complete before cutting, so a pause in the middle of a sentence doesn't split it. The pause length then works as the maximum: after that long, the part is cut anyway.

## Dictating in parts

<img src="images/long-form/next-tapped.png" width="320" alt="Tapping Next"> <img src="images/long-form/segment-inserted.png" width="320" alt="The first part arrives while recording continues">

In long-form mode the recording bar has a **Next** button (⏩) where the pause button usually is.

1. Tap the microphone and start talking.
2. At a natural break, tap **Next**. The microphone keeps running; the part you just finished is sent. The button flashes on every cut, also on automatic ones.
3. A small sync icon with a number next to the timer shows how many parts are still being transcribed.
4. Finished parts appear in the field in order while you keep talking.
5. Tap the microphone to stop. The last part is transcribed, then the whole dictation goes through [auto-formatting, automatic prompts](Rewording-and-prompts#automatic-prompts) and [mappings](Custom-words-and-mappings) once and replaces the preview.

The **bin** ends the recording but keeps everything already cut; only the current, unfinished part is thrown away.

## Good to know

- In **Next button** mode a part grows until you tap Next. On very long dictations, tap Next at natural breaks.
- Each part is transcribed with the end of the previous text as context, so sentences continue naturally.
- A part with no speech is skipped. **Speed up audio** applies to each part; **Trim long pauses** does not apply.
- **On a bad connection** nothing is lost, even with *Keep audio* off:
  - If a part fails twice, the parts that came through are inserted, and **Text incomplete, recording in History** appears. The [History](History-and-statistics) keeps the whole recording; **↻** there transcribes all of it again.
  - If nothing came through at all, the dictation ends like any failed one: **↻ Try again** sends the whole recording again, and it is also in the History.
  - Tapping stop while parts are still being transcribed keeps the recording the same way. If none had arrived yet, **Stopped, recording kept** offers **↻**.
  - Setting **On-device (offline)** as the [fallback](Transcription-providers#choosing-the-transcription-provider-and-a-fallback) lets the phone transcribe the parts the provider can't take.
- While long-form is on, **Hold to record** is not available: holding the idle microphone picks an audio file instead.
- Long-form is not used for [real-time](Realtime-and-live-preview) dictations, the [live prompt](Rewording-and-prompts#the-live-prompt) and system voice input.
- Closing the keyboard or turning off the screen during a long-form dictation finishes it as if you had tapped stop.
- From the [floating button](Floating-button), the parts appear in the button's caption and are written into the field when you stop.
