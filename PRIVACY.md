# Privacy Policy

**Nasira's English Tutor** — a spoken English practice app for Android

- **App name:** Nasira's English Tutor
- **Package name:** `com.lfmpixel.lfm`
- **Developer:** Huzail Imran
- **Contact:** huzailimran6688@gmail.com
- **Effective date:** 23 December 2026
- **Last updated:** 23 December 2026

---

## The short version

Nasira's English Tutor is a conversation partner for practising everyday English. You **talk** (tap Speak) or **type** a message in English. Nasira answers in text, corrects you gently, and reads her reply aloud.

- **Your conversation is not saved.** Messages live only in the app's memory on this screen. Closing or restarting the app, or tapping **Start over**, clears them.
- **No account, no sign-up, no ads, no analytics and no tracking.** The developer runs no server and receives no copy of your conversations.
- **To answer you, the app sends your message and recent conversation turns to a third-party AI service over an encrypted HTTPS connection.** These are free, publicly accessible AI gateways with no login. Do not share sensitive personal information while practising.
- **Speech recognition and read-aloud use the services built into your phone** (for example, Google Speech Services and Google Text-to-Speech). Depending on your device and its settings, those services may process your voice or text on the device or on their own servers under their own privacy policies.
- **If the AI service cannot be reached** (for example, no internet), the app answers with a small built-in offline grammar helper and sends nothing.

---

## 1. Who we are

Nasira's English Tutor is an independent Android app developed by Huzail Imran. The developer does not operate any backend service for the app and does not collect personal data from it.

If you have a privacy question or request, contact **huzailimran6688@gmail.com**.

---

## 2. What the app stores, and where

The app does **not** save your conversations or any other personal content to storage.

- **In memory only:** the messages on the practice screen (what you said or typed and Nasira's replies) are held in the app's working memory while the screen is open. They are cleared when you tap **Start over**, when you leave the app, or when Android closes the app. They are not written to the app's storage, are not backed up, and are not synced.
- **Settings:** the app does not ask you to configure any settings or API keys, and saves none.
- **Android backup:** cloud backup and device-to-device transfer are disabled for the app's data (`allowBackup="false"`).
- **Crash logs and Android logs:** standard Android system logs may be kept by your phone and are governed by your device's settings and Google's policies. The app has no crash-reporting SDK.

---

## 3. What we do not collect

- **No account or login.** We never ask for your name, email address or phone number.
- **No developer server.** Your messages, voice and replies are not sent to the developer.
- **No saved history.** The app keeps no notes, chat history, journal or profile.
- **No analytics or telemetry.** No usage events, screens, sessions or identifiers are reported.
- **No advertising.** No ad SDK, and no advertising identifier (GAID) is read.
- **No automatic crash reporting.**
- **No location, contacts, camera, calendar, files or storage access.**
- **No third-party trackers, pixels or social SDKs.**

---

## 4. Permissions the app requests

The app asks only for what it needs, and only when it needs it.

| Permission | Why it is used |
|---|---|
| `INTERNET` | To send your message and recent conversation turns over HTTPS to the AI service that writes Nasira's reply. |
| `RECORD_AUDIO` | Only when you tap **Speak**, so the phone's speech recognition service can turn your spoken English into text. You can refuse it and still type all messages. |

The app does not request camera, contacts, location, calendar, notification, storage or biometric permissions.

---

## 5. When the app uses the internet

### 5.1 AI tutor replies

When you tap **Send**, press the keyboard's send key, tap a suggestion chip, or finish a spoken message, the app sends a request over **HTTPS** to one AI chat service. The request contains:

- a fixed tutor instruction (to reply briefly, gently correct mistakes and keep the conversation going);
- the text of your new message (typed by you, or produced from your speech by the phone's speech recognition service);
- up to the last ten turns of the current on-screen conversation, as context;
- standard technical request data such as your IP address, app version and device network details.

The app tries these three services **in order** and stops at the first one that answers:

| Order | Service | Endpoint |
|---|---|---|
| 1 | free.ai | `api.free.ai` |
| 2 | Kilo AI Gateway | `ai-gateway.kilo.ai` |
| 3 | flm.stonech.at | `flm.stonech.at` |

No login or API key is used, and the developer does not receive a copy of the request or the reply. These services are independent third parties; their own terms and privacy policies apply to what they receive, how long they keep it and where they process it. Because the same message may be tried with the next service if an earlier one fails, it may reach more than one of them.

### 5.2 Offline fallback

If no AI service can be reached, the app replies using a small built-in grammar helper. In that case nothing is sent over the internet for that message.

### 5.3 Speech recognition and read-aloud

- **Listening:** when you tap **Speak**, the app asks Android's speech recognition service, usually **Google Speech Services** (`com.google.android.tts` on many devices) or the recognition service chosen in your phone's settings, to transcribe your speech. Depending on your device, language pack and settings, that service may recognise speech on the device or send audio to the provider's servers. The app itself receives only the recognised text and a volume level for the waveform.
- **Read-aloud:** replies are spoken by your phone's **text-to-speech engine** (usually Google Text-to-Speech or the engine selected in your phone's settings). The reply text is handed to that engine to be spoken. The app does not record your voice, store audio, or keep the recognised text after the conversation is cleared.

Those services are provided by your phone's platform or the provider selected in system settings, not by the developer, and their own privacy policies govern them.

### 5.4 No other network use

The app has no update check, no analytics upload, no ads and no remote configuration. It refuses unencrypted HTTP traffic.

---

## 6. Sharing and other apps

The app does not share data with the developer or with any other app. It does not have share, export or social features. It only opens the Android system microphone permission prompt on first use and hands speech/text to the phone's speech and text-to-speech services as described above.

---

## 7. Data retention and deletion

The developer holds no data about you, so there is nothing for the developer to retain or delete.

| Data | Where it lives | How it is removed |
|---|---|---|
| Current conversation on screen | App memory only | Tap **Start over**, leave the app, close it, or restart the phone |
| Recognised speech text | App memory only, after the speech service returns it | Same as above |
| Voice audio | Handled by your phone's speech recognition service; the app does not receive or store it | Controlled by that service and your device settings |
| Reply text sent to the text-to-speech engine | Handed to the speech engine to be spoken; not stored by the app | Controlled by that engine |
| Requests to AI services | Received by the third-party service that answered (or was attempted) | Governed by that service's own privacy policy |
| App installation and Android system logs | Your phone | Uninstall the app; clear or reset system logs in Android |

Uninstalling the app removes the app and everything it kept in memory or in its private storage.

---

## 8. Security

- All requests from the app to AI services use **HTTPS / TLS**. The app does not permit cleartext (unencrypted) network traffic.
- The app keeps your conversation only in memory and stores no files or API keys.
- No app and no network is perfectly secure. Please do not say or type passwords, payment details, identity numbers, health details or other sensitive personal information while practising. Remember that speech recognition can make mistakes, and that replies are generated by AI and may be wrong.

---

## 9. Children's privacy

Nasira's English Tutor is a general-audience English practice app and is not directed at children under 13 (or the minimum age required in your country). The developer does not knowingly collect information from anyone, of any age. Because the app sends messages to third-party AI services and uses the device's speech services, children should use it only with a parent or guardian's permission and supervision, and those third-party services' own age terms apply.

---

## 10. Your rights

Privacy laws such as the GDPR and CCPA give you rights to access, correct, export and delete personal data. Because the developer does not collect or hold any of your data, there is nothing for the developer to look up or erase, and you control everything directly:

- **Clear the conversation:** tap **Start over** inside the app, or close the app.
- **Stop internet use:** turn on airplane mode or disconnect from the internet; the app will use its built-in fallback instead.
- **Stop microphone use:** deny the microphone permission, or type your messages instead.
- **Remove the app:** uninstall Nasira's English Tutor from Android settings.
- **Requests to third parties:** contact the relevant AI or speech service directly about data it processed under its own policy.

If you believe your data has somehow reached the developer, contact **huzailimran6688@gmail.com** and we will investigate.

---

## 11. International transfers

The developer does not collect or transfer your data. When you send a message, the third-party AI service and your phone's speech recognition or text-to-speech provider may process data on servers in the United States or other countries under their own privacy policies.

---

## 12. Third-party services

The app bundles no third-party analytics, advertising or crash-reporting SDKs. These external services are involved only as you use the app's features:

| Service | When it is contacted | What it receives | Governed by |
|---|---|---|---|
| free.ai (`api.free.ai`) | When you send a message, first attempt | Tutor instruction, current conversation turns, IP address and technical request data | free.ai's privacy policy |
| Kilo AI Gateway (`ai-gateway.kilo.ai`) | If free.ai fails, second attempt | Same as above | Kilo's privacy policy |
| flm.stonech.at | If the first two fail, third attempt | Same as above | flm.stonech.at's privacy policy |
| Speech recognition service on your phone (usually Google Speech Services) | When you tap **Speak** | Your voice audio and language setting, processed per the service | The provider's privacy policy (for Google, Google's privacy policy) |
| Text-to-speech engine on your phone (usually Google Text-to-Speech) | When Nasira reads a reply aloud | The reply text and language setting | The provider's privacy policy |
| Google Play | App installation and updates | Standard store data | Google's privacy policy |

---

## 13. Changes to this policy

If this policy changes, the updated version will be published at https://huzailimran6688-afk.github.io/nasiras-english-tutor-privacy/ with a new **Last updated** date. Material changes will be noted in the app's release notes or store listing. Continued use of the app after an update means you accept the revised policy.

---

## 14. Contact

**Huzail Imran**  
Email: **huzailimran6688@gmail.com**

---

## Summary

| Question | Answer |
|---|---|
| Do you collect personal data? | No |
| Do you have a server? | No. Messages go directly from your phone to a third-party AI service over HTTPS |
| Are there ads? | No |
| Is there analytics or tracking? | No |
| Is my conversation saved? | No. It stays in memory on the screen and clears when you tap Start over or leave the app |
| Does it work offline? | Only the built-in grammar-helper fallback; normal AI replies need an internet connection |
| What needs internet? | AI replies. Speech recognition may also need internet depending on your phone's service |
| Can I delete my data? | Yes — tap Start over, close the app, or uninstall it |
| Do you share data with third parties? | Only as needed to answer: the message and recent turns go to an AI service, and speech/text go to your phone's speech services |
