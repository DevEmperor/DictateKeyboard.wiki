With real-time transcription, your provider transcribes while you are still speaking, so the text is ready the moment you stop. You can watch the words appear in the field, or keep them hidden until you stop.

<img src="images/realtime/live-preview-1.png" width="320" alt="Words appearing while speaking"> <img src="images/realtime/live-preview-2.png" width="320" alt="The text grows and is corrected"> <img src="images/realtime/live-done.png" width="320" alt="The finished text">

## Turning it on

<img src="images/dictation/realtime-dialog.png" width="300" alt="The real-time dialog">

**Settings → Dictate → Recording → Real-time transcription**

- **Off**: Dictate records first and transcribes after you stop (the default).
- **Show the text while I speak**: the words are typed into the field as they arrive and corrected in place as the provider revises them.
- **Show the text only when I stop**: the stream runs just as fast, but the field stays untouched until you stop; then the whole text appears at once. Choose this if the words changing in front of you are distracting.

## Which providers can do it

Real-time works with **OpenAI, Google Gemini, Soniox, ElevenLabs Scribe, Deepgram, AssemblyAI, xAI (Grok)**, your own server if it speaks the OpenAI real-time protocol, and the [on-device engine](On-device-transcription) with a streaming ("live") model.

It does not work with Dictate Cloud, Groq, OpenRouter and the other providers. With those, the setting is simply ignored and dictation works the normal way. A cloud provider also needs its API key.

## What to expect

- During a real-time recording the microphone shows a **stop square** instead of the send arrow.
- If the stream fails, the complete recording is transcribed the normal way instead. No text is lost.
- The language is fixed when the stream starts. Changing the language during the recording applies to the next one.
- **Editing during the dictation:** if you change the live text in the field, what you see becomes yours and is no longer revised. The dictation continues at the cursor.
- At the end, [auto-formatting and automatic prompts](Rewording-and-prompts#automatic-prompts) run on the finished text, which then replaces the preview.
- **Skip silent recordings** and **Trim long pauses** do not apply to a real-time stream.
- The [floating button](Floating-button) and the [live prompt](Rewording-and-prompts#the-live-prompt) never type words into the field while you speak. The floating button shows them in a small caption instead.
- When real-time is in use, [long-form dictation](Long-form-dictation) is not.

## On a slow connection

Real-time sends your voice while you speak, and that needs an upload of about 250 to 350 kbit/s depending on the provider. Weak signal indoors or a crowded network can be slower than that. Then part of what you said is still waiting on the phone when you stop.

- After you stop, Dictate shows *Transcribing…* until everything has been sent and the provider has finished. The text may keep growing during that time. The slower the connection and the longer the dictation, the longer this takes.
- Only if nothing at all gets through for 10 seconds is the connection treated as lost. The complete recording is then transcribed the normal way.
- Real-time is still the faster choice here: it uses the time you spend speaking to send, while normal transcription starts sending only when you stop.
