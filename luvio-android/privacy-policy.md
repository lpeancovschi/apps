---
layout: policy
title: Privacy Policy
app: "Luvio: Learn Languages"
source_id: "1950c3c03e080278"
---
Effective date: December 26, 2026

This policy explains how Luvio handles information in the app for Android and in the Practice widget.

Contact: appcontactap@gmail.com

## How Luvio works

Luvio does not require a sign-in account. Your learning record stays on your device and, when Android backup is on, in the private backup of your Google Account. Online tutoring and speech use our backend hosted by Cloudflare, which forwards text to OpenAI or Inworld. The backend also keeps the device, security, usage, and subscription metadata described below.

Luvio does not sell personal information, show ads, collect usage analytics of its own, or track you across other companies’ apps or websites.

## Information on your device and in your Google backup

Your lessons, conversations, corrections, vocabulary, progress, learning preferences, and app settings are stored on your device. When backup is turned on in Android settings, Android can keep a copy of your learning data and app settings in your Google Account and restore it on a new phone. We cannot see that copy.

Speech recognition runs on the device, through the speech service installed on your phone. Luvio does not upload your microphone recording. That service may download a speech model for the language you are practicing. The resulting transcript can be sent as text for online tutoring if you allow AI data sharing.

Without Luvio Plus, saved words are read aloud by the speech engine installed on your phone. Its maker decides whether it works on the device or online.

Practice reminders are scheduled on your device. When supported, Google’s ML Kit translates on the device, after downloading a language model from Google. The text you translate this way is not sent to Google. ML Kit does send Google technical information about the device and app, identifiers for the installation, and performance and error data, which Google uses for diagnostics and usage analytics. When an online tutor or translation request is used instead, the relevant text goes through the services below.

## Text sent for tutoring and speech

Before sending text for AI tutoring or online speech, Luvio asks you to allow AI data sharing. You can change this choice in Settings. Without permission, you can continue using the app’s available offline features.

To write, correct, or translate a reply, the app sends text through our Cloudflare backend to OpenAI. This can include what you type, the transcript of what you say, recent conversation lines, and learning context such as your languages, level, goals, topics, and lesson.

To speak text, the app sends it through our Cloudflare backend to Inworld. This can include the tutor’s reply or lesson text, the selected voice and language, speech settings, and recent tutor lines used for speech continuity. Your microphone recording is not sent to Inworld.

Personal details you include in a conversation become part of the text sent. Avoid including information you do not want these services to process.

Our backend processes these requests to provide replies and speech. Apart from replies you report, it does not store conversation text, microphone recordings, or generated audio in its database. It does not maintain a server transcript or audio archive. OpenAI, Inworld, and Cloudflare have their own processing and retention practices; the backend retention periods below do not describe those providers’ practices.

## Reported replies

If you report a reply of the tutor, the app sends that reply, the reason you chose, and the language you are learning to our backend. What you said is not sent with it, although a reply can repeat your words. The backend stores the report with your installation key and the time, so that we can review the tutor’s replies and limit misuse. Reports are deleted after 90 days.

Provider information:

- Cloudflare: <https://www.cloudflare.com/privacypolicy/>
- OpenAI: <https://openai.com/enterprise-privacy/>
- Inworld: <https://inworld.ai/privacy>
- Google: <https://policies.google.com/privacy>
- Google ML Kit: <https://developers.google.com/ml-kit/android-data-disclosure>

Luvio does not use your conversations to train a model of its own.

## Device, security, and usage metadata

Our Cloudflare backend uses Android key attestation to verify app installations and signed requests. The app creates a key in the phone’s secure hardware and sends certificates that describe the key, the app, and the security state of the phone. The backend checks them and does not keep them. It keeps an installation key identifier, its public verification key, verification counters, and a registration timestamp. These identify an installation without requiring a name or email address.

The backend also keeps short-lived authentication challenges and session-token hashes, request identifiers, request type and time, concurrency records, voice-preview counts, and the lesson identifiers used to maintain free-lesson access. These records are linked to an installation or verified subscription. They support authentication, replay prevention, abuse prevention, and access to app features. They are not usage analytics.

Cloudflare receives network information, including your IP address, when you connect. The backend temporarily uses IP addresses in authentication rate-limit counters. It does not derive your location from them.

## Subscriptions and Google Play verification

Google Play processes purchases and charges your Google Play account. Luvio does not receive your payment card number, billing address, Google Account password, or Google Account email.

The app checks purchases with Google Play and sends the purchase record it receives, with Google’s signature, to our Cloudflare backend. The record contains the order number, the product, the time of purchase, the purchase token, and the state of the subscription. The backend checks the signature and does not keep the record. It keeps a fingerprint (a one-way hash) of the purchase token, linked to the installation, and the time when access ends. Access lasts one day at a time and is renewed when the app checks with Google Play again, including on another installation.

Google’s app reviewers can open Luvio Plus with a review code. The backend then keeps the installation key and the time when that access ends.

## How long backend records remain

- Sessions expire after 15 minutes and authentication challenges after 2 minutes. Expired records become eligible for cleanup shortly afterward.
- IP-based authentication rate-limit counters expire after 10 minutes. Other short-lived security counters can expire sooner.
- Request and replay-prevention records become eligible for cleanup after 7 days.
- Reported replies are deleted after 90 days, even if the service is not used.
- The fingerprint of a Google Play purchase becomes eligible for cleanup when its access ends, one day after the last check. Request records linked to it follow the 7-day period above.
- Daily voice-preview counters become eligible for cleanup after about 8 days.

Except for reported replies, cleanup runs during later authentication requests, so records may remain beyond these periods if the service is not used. Installation keys and verification counters, free-lesson identifiers, and records of review access have no automatic deletion period. They remain to maintain security and feature access unless removed in response to a request or an operational change.

## Your choices and deletion

You can type instead of speaking, turn spoken replies and reminders off, and change microphone and notification permissions in Android settings. You can withdraw AI data-sharing permission in Luvio Settings to stop future text requests to the online tutor and speech services. Withdrawing permission does not remove information already processed.

Deleting Luvio removes the app’s local learning data and its security key. A copy already in your Google backup follows your Google Account; you can delete backups in Google Drive or in Android settings. Deleting the app does not automatically delete backend installation or lesson-access records, or replies you reported, and it does not cancel a Google Play subscription.

To request access, correction, or deletion of backend information, contact appcontactap@gmail.com. Because Luvio has no sign-in account or email profile, we may need your help to identify the relevant installation or purchase records. Provider-held information is also subject to the providers’ policies and applicable rights.

## Children and privacy rights

Luvio is not directed to children under 13. If you believe a child under 13 has provided personal information through the app, contact us.

Depending on where you live, you may have rights to access, correct, delete, restrict, object to processing, or receive a copy of personal information. Contact appcontactap@gmail.com to make a request. You may also complain to your local data protection authority.

We do not sell personal information or share it for cross-context behavioral advertising.

## Changes and contact

Updated policies will appear in the app and on our public privacy-policy page (<https://lpeancovschi.github.io/apps/luvio-android/privacy-policy>) with a revised effective date.

Luvio  
appcontactap@gmail.com
