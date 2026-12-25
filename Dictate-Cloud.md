Dictate Cloud lets you dictate without an account at an AI provider and without an API key. You buy dictation credit in the app through Google Play, and Dictate's own server does the transcription and rewording for you.

It is entirely optional. Dictate works just as well with your own key from a provider of your choice, and then you pay that provider directly.

<img src="images/cloud/cloud-screen-1.png" width="300" alt="Dictate Cloud"> <img src="images/cloud/cloud-screen-2.png" width="300" alt="Dictate Cloud, further down">

**Settings → Dictate → AI providers → Dictate Cloud**

## How credit works

- Credit is counted in **minutes of dictation**. A minute of dictation costs a minute; a rewording costs a few seconds.
- Credit **never expires** and is only used when you dictate.
- There is no subscription. You buy a pack when you need it; bigger packs are cheaper per minute.
- Buying credit does not switch your provider by itself (unless you had no working provider yet). When you have credit but dictate through another provider, **Dictate through Dictate Cloud** switches both transcription and rewording to it.
- When 10 minutes or less are left, the Smartbar shows **Credit almost gone** with a **Top up** button.

The credit packs are only shown in the version of Dictate installed from Google Play, with a Play account signed in.

## The recovery code

Write down your **recovery code**. Google does not restore used-up credit after a reinstall, so this code is the only way to get your remaining minutes onto a new phone. It also lets you use the same credit on a second device: tap **Restore credit** on the other device and enter the code. A credit account can be used on a limited number of devices at once; the app shows them and lets you sign one out.

## What Dictate Cloud can't do

- **Real-time transcription** is not available on credit: it costs about four times as much per minute. The [on-device engine](On-device-transcription) does it offline and for free.
- The AI model and how hard it thinks are chosen by the server, so model choice, reasoning effort and custom endpoints are not available.

Everything else works as usual: prompts, history, the floating button, long-form dictation and the watch.

## Privacy

- Your recordings and texts are passed straight through and never written to disk.
- Only numbers are kept: which account, when, how long, with which model, what it cost and whether it worked.
- There is no name, no email address and no Google account behind a credit account, only a random ID.
- Payment is handled by Google; Dictate never sees your payment details.
- The server is open source, in the [`cloud/`](https://github.com/DevEmperor/DictateKeyboard/tree/main/cloud) folder of the app's repository. [`meter.ts`](https://github.com/DevEmperor/DictateKeyboard/blob/main/cloud/src/meter.ts) is the part that records a dictation, so you can check for yourself that it writes numbers only.

Details are in the [privacy policy](https://github.com/DevEmperor/DictateKeyboard/blob/main/PRIVACY_POLICY.md).

## Deleting your account

**Delete account** at the bottom of the screen removes your credit account. Any remaining credit is forfeited and cannot be refunded. Purchase records are kept for ten years, as tax law requires. If you no longer have the app, you can also delete it at [api.dictatekeyboard.com/delete](https://api.dictatekeyboard.com/delete).
