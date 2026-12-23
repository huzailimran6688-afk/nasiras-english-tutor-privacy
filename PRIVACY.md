# Privacy Policy

**Nasira's English Tutor** — an English-learning app for Urdu speakers on Android

- **App name:** Nasira's English Tutor
- **Package name:** `com.lfmpixel.lfm`
- **Developer:** Huzail Imran
- **Contact:** huzailimran6688@gmail.com
- **Effective date:** 23 December 2026
- **Last updated:** 23 December 2026

---

## The short version

Nasira's English Tutor helps you learn English through short lessons, a speaking and typing lab, spaced-repetition review, a dictionary and a voice tutor. You can **talk** (tap Speak) or **type** in English or Urdu.

- **Your chats and progress are saved only on this phone.** Tutor conversations, lesson progress, saved words, review schedule, mistakes, activity history and settings live in the app's private storage on your device. They are not uploaded to the developer and are not backed up to the cloud. You can clear them at any time in **Settings**.
- **No account, no sign-up, no ads, no analytics and no tracking.** The developer runs no server and receives no copy of your conversations or progress.
- **To answer you, the app sends your message and recent conversation turns to a third-party AI service over an encrypted HTTPS connection.** These are free, publicly accessible AI gateways with no login. Do not share sensitive personal information while practising.
- **You can switch to a local AI model instead.** Settings → AI engine lets you choose "Local model" and point the app at a local server you run yourself (for example llama.cpp or Ollama on this phone or on a PC on your Wi-Fi) with a local omni model such as LFM3-Omni-2B, Qwen2.5-Omni-3B, MiniCPM-o or Gemma 3n. In local mode your messages go only to that local server and are not sent to the free AI gateways, Microsoft, or the developer. Text to a local server on your Wi-Fi may travel over unencrypted HTTP, so use local mode only on networks you trust.
- **Dictation is on-device.** Speech is transcribed by **Whisper (whisper.cpp)** running natively on your phone; recorded audio is processed in memory and is not stored or uploaded. The app downloads the Whisper model file once from Hugging Face. If Whisper is not installed or you choose Phone speech, your phone's speech recognition service is used instead.
- **Replies are read aloud with neural voices** streamed from Microsoft's online read-aloud speech service over an encrypted connection, with your phone's built-in text-to-speech as a fallback when offline. You can choose the English and Urdu voices.
- **If the AI service cannot be reached** (for example, no internet), the app answers with a small built-in offline grammar helper; lessons, review, typing, dictionary and grammar tools also work offline.

---

## 1. Who we are

Nasira's English Tutor is an independent Android app developed by Huzail Imran. The developer does not operate any backend service for the app and does not collect personal data from it.

If you have a privacy question or request, contact **huzailimran6688@gmail.com**.

---

## 2. What the app stores, and where

Everything you create in the app is stored **only in the app's private storage on this phone** so that your progress and history are there when you come back.

- **Tutor conversations:** chat sessions (title, language mode, timestamps) and their message transcripts are saved locally so you can reopen and continue them from the History screen or sidebar.
- **Learning progress:** completed lessons, best scores, saved vocabulary words and their review schedule, mistakes waiting to be fixed, achievements and daily goals.
- **Activity history:** a local log of completed activities (lessons, reviews, speaking/typing practice, tutor turns) is used to show your streak, quests and practice heatmap.
- **Settings:** daily XP goal, speech engine choice (Whisper on-device or Phone speech), chosen English/Urdu voice names, AI engine choice (Default online or Local model), local server URL and selected local model name.
- **Local model downloads:** local AI model files are not bundled with or downloaded by the app. If you choose Local model mode you run your own local server and models; the app stores only the server address and model name you enter.
- **Whisper model file:** if you download on-device dictation, the model file (about 74 MB or 142 MB) is stored in the app's private files folder and can be deleted in Settings.
- **Not saved:** voice recordings are processed in memory for dictation and are not stored. Audio replies from the read-aloud service are streamed for playback and are not saved.
- **Android backup:** cloud backup and device-to-device transfer are disabled for the app's data (`allowBackup="false"`). Nothing is synced to an account or server.
- **Crash logs and Android logs:** standard Android system logs may be kept by your phone and are governed by your device's settings and Google's policies. The app has no crash-reporting SDK.

You can delete your local data at any time in **Settings**: "Clear conversation history" deletes chats only, and "Reset all progress & chats" deletes everything listed above (except the downloaded Whisper model, which has its own "Delete Whisper model" button). Uninstalling the app removes all of it.

---

## 3. What we do not collect

- **No account or login.** We never ask for your name, email address or phone number.
- **No developer server.** Your messages, voice, progress and replies are not sent to the developer.
- **No cloud history.** Your chats and progress stay on your device; they are not backed up or synced by the app.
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
| `INTERNET` | To send your message and recent conversation turns over HTTPS to the AI service that writes Nasira's reply (or to the local AI server address you configure in Local model mode); to stream neural voice audio over an encrypted connection; and to download the optional Whisper dictation model once. |
| `RECORD_AUDIO` | Only when you tap Speak, Say it or the microphone button, so your speech can be transcribed on the device by Whisper (or by your phone's speech recognition service if you choose Phone speech). You can refuse it and still type everything. |

The app does not request camera, contacts, location, calendar, notification, storage or biometric permissions.

---

## 5. When the app uses the internet

### 5.1 AI tutor replies

When you send a tutor message (typed or spoken), or tap a suggestion chip, the app sends a request over **HTTPS** to one AI chat service. The request contains:

- a fixed tutor instruction (to reply briefly, gently correct mistakes and keep the conversation going);
- the text of your new message (typed by you, or produced from your speech by on-device Whisper or the phone's speech service);
- up to the last ten turns of the current conversation, as context;
- standard technical request data such as your IP address, app version and device network details.

The app tries these three services **in order** and stops at the first one that answers:

| Order | Service | Endpoint |
|---|---|---|
| 1 | free.ai | `api.free.ai` |
| 2 | Kilo AI Gateway | `ai-gateway.kilo.ai` |
| 3 | flm.stonech.at | `flm.stonech.at` |

No login or API key is used, and the developer does not receive a copy of the request or the reply. These services are independent third parties; their own terms and privacy policies apply to what they receive, how long they keep it and where they process it. Because the same message may be tried with the next service if an earlier one fails, it may reach more than one of them.

#### Local model mode (optional)

If you choose **Settings → AI engine → Local model**, the app does not send your tutor messages to free.ai, Kilo AI Gateway or flm.stonech.at. Instead it sends them to the local server address you enter (for example `http://127.0.0.1:8080` for a server on the same phone, or your computer's local Wi-Fi address). That local server is run by you, not by the developer. When the selected local model has a `/tts` endpoint, the reply text is sent to the same local server to generate speech audio; otherwise the reply is read with the app's neural or phone text-to-speech voices as described above. The app never falls back to the cloud AI gateways automatically while Local model mode is selected. If the local address uses `http://`, that traffic is not encrypted and only goes over your own network or loopback — use local mode only on networks you trust, or configure your local server with HTTPS.

### 5.2 Offline fallback and offline learning

If no AI service can be reached, the tutor replies using a small built-in grammar helper and no message is sent over the internet. Lessons, phrase practice (typing and dictation exercises), typing drills, review, dictionary, grammar and verb tools work offline because their content is bundled in the app. Reading fallback replies aloud still tries the online neural voice and, if that is unreachable too, falls back to your phone's text-to-speech engine.

### 5.3 Dictation, speech recognition and read-aloud

- **Whisper dictation (recommended):** when you tap the microphone, the app records your voice and transcribes it **on the device** with Whisper (`whisper.cpp`) running natively. The recording is processed in memory and is not stored or uploaded. To set this up, the app downloads a Whisper model file (`ggml-base.bin` or `ggml-tiny.bin`) once from **Hugging Face** (`huggingface.co/ggerganov/whisper.cpp`) over HTTPS. Hugging Face receives standard download request data such as your IP address and user agent, but never your voice or conversations. The model then works without internet.
- **Phone speech (fallback and optional choice):** if the Whisper model is not downloaded or you switch the speech engine to Phone speech in Settings, the app asks Android's speech recognition service — usually **Google Speech Services** — to transcribe your speech in English (`en-US`) or Urdu (`ur-PK`). Depending on your device, language pack and settings, that service may recognise speech on the device or send audio to the provider's servers. The app receives only the recognised text and a volume level for the waveform.
- **Read-aloud (neural voices):** to read replies, phrases and words aloud in natural English and Urdu voices, the app sends the sentence being spoken, its language and the chosen voice name to **Microsoft's online read-aloud speech service** (`speech.platform.bing.com`) over an encrypted TLS WebSocket connection. The audio is streamed back and played immediately; the app does not store the text sent or the audio returned. Microsoft's privacy policy governs that service.
- **Read-aloud (fallback):** if the online neural voice cannot be reached (for example, no internet or a network block), the text is spoken by your phone's **text-to-speech engine** (usually Google Text-to-Speech or the engine selected in your phone's settings). The text is handed to that engine to be spoken.
- The app does not record or keep your voice audio and does not keep recognised speech beyond the message stored in your local chat history.

Those services are provided by Microsoft, Hugging Face, your phone's platform, or the provider selected in system settings — not by the developer — and their own privacy policies govern them.

### 5.4 No other network use

The app has no update check, no analytics upload, no ads and no remote configuration. All built-in internet services (AI gateways, Microsoft read-aloud, Hugging Face download) use HTTPS/TLS. The optional Local model mode connects only to the local server address you configure; if that address uses `http://` on your local network, that local connection is unencrypted and is your choice.

---

## 6. Sharing and other apps

The app does not share data with the developer or with any other app. It does not have share, export, social or cloud-sync features. It only opens the Android system microphone permission prompt when you first use voice input and sends text to the AI tutor services, Microsoft's online read-aloud service and (for the model download) Hugging Face as described above.

---

## 7. Data retention and deletion

The developer holds no data about you, so there is nothing for the developer to retain or delete. Everything the app saves stays on your phone until you remove it.

| Data | Where it lives | How it is removed |
|---|---|---|
| Tutor chats, sessions and transcripts | App private storage on this phone | Settings → Clear conversation history; or Reset all progress & chats; or uninstall the app |
| Lesson progress, saved words, review schedule, mistakes, activity history, achievements and settings | App private storage on this phone | Settings → Reset all progress & chats; or uninstall the app |
| Whisper model file (optional download) | App private storage on this phone | Settings → Delete Whisper model; or uninstall the app |
| Voice recordings for dictation | Processed in memory on the device only; not stored | Never retained |
| Recognised speech text | Kept as a message in your local chat history if used in the tutor; otherwise in memory only | Delete the chat, clear history, or reset all data |
| Reply text sent to Microsoft's online read-aloud service | Sent over an encrypted connection to produce speech audio; not stored by the app | Governed by Microsoft's privacy policy |
| Reply text sent to the phone's text-to-speech engine (fallback) | Handed to the speech engine to be spoken; not stored by the app | Controlled by that engine |
| Requests to AI services | Received by the third-party service that answered (or was attempted) | Governed by that service's own privacy policy |
| Model download request to Hugging Face | Received by Hugging Face's download service | Governed by Hugging Face's privacy policy |
| App installation and Android system logs | Your phone | Uninstall the app; clear or reset system logs in Android |

Uninstalling the app removes the app and everything it stored in its private storage.

---

## 8. Security

- All requests from the app to the built-in AI, read-aloud and model-download services use **HTTPS / TLS**. The optional Local model mode connects only to the server address you enter; use HTTPS or a trusted local network, because `http://` traffic to a local server is not encrypted.
- Your chats and progress are kept in the app's private storage on this phone (protected by Android's app sandbox), not on a developer server. Android cloud backup and device transfer are disabled for the app's data.
- No app and no network is perfectly secure. Please do not say or type passwords, payment details, identity numbers, health details or other sensitive personal information while practising. Remember that speech recognition can make mistakes, and that replies are generated by AI and may be wrong.

---

## 9. Children's privacy

Nasira's English Tutor is a general-audience English practice app and is not directed at children under 13 (or the minimum age required in your country). The developer does not knowingly collect information from anyone, of any age. Because the app sends messages to third-party AI services, streams read-aloud text to Microsoft and uses the device's speech services, children should use it only with a parent or guardian's permission and supervision, and those third-party services' own age terms apply.

---

## 10. Your rights

Privacy laws such as the GDPR and CCPA give you rights to access, correct, export and delete personal data. Because the developer does not collect or hold any of your data, there is nothing for the developer to look up or erase, and you control everything directly on your phone:

- **Clear your chats:** open **Settings → Clear conversation history**.
- **Delete all app data:** open **Settings → Reset all progress & chats**, or uninstall the app.
- **Delete the Whisper model:** open **Settings → Delete Whisper model**.
- **Stop internet use:** turn on airplane mode or disconnect from the internet; lessons, review, typing, dictionary, grammar tools and the offline grammar helper keep working, and dictation keeps working if the Whisper model is downloaded.
- **Stop microphone use:** deny the microphone permission, switch speech input to Phone speech, or type your messages instead.
- **Remove the app:** uninstall Nasira's English Tutor from Android settings.
- **Requests to third parties:** contact the relevant AI, read-aloud, Hugging Face or speech service directly about data it processed under its own policy.

If you believe your data has somehow reached the developer, contact **huzailimran6688@gmail.com** and we will investigate.

---

## 11. International transfers

The developer does not collect or transfer your data. When you send a message, have a reply read aloud or download the Whisper model, the third-party AI service, Microsoft's online read-aloud service, Hugging Face and your phone's speech recognition or text-to-speech provider may process data on servers in the United States or other countries under their own privacy policies.

---

## 12. Third-party services

The app bundles no third-party analytics, advertising or crash-reporting SDKs. These external services are involved only as you use the app's features:

| Service | When it is contacted | What it receives | Governed by |
|---|---|---|---|
| free.ai (`api.free.ai`) | When you send a tutor message, first attempt | Tutor instruction, current conversation turns, IP address and technical request data | free.ai's privacy policy |
| Kilo AI Gateway (`ai-gateway.kilo.ai`) | If free.ai fails, second attempt | Same as above | Kilo's privacy policy |
| flm.stonech.at | If the first two fail, third attempt | Same as above | flm.stonech.at's privacy policy |
| Your local AI server (address you enter in Settings → AI engine → Local model) | Only when Local model mode is selected | Your tutor messages, recent conversation turns and (if supported) reply text for `/tts` — sent only to the server you run; not to the developer | You control that server and its network |
| Hugging Face (`huggingface.co`) | When you download the Whisper dictation model (once, optional) | Standard download request data such as IP address and user agent; not your voice or messages | Hugging Face's privacy policy |
| Whisper (`whisper.cpp`, on-device) | When you tap the microphone with Whisper selected | Nothing leaves the phone; audio is transcribed locally | Open-source software (MIT), no service | 
| Speech recognition service on your phone (usually Google Speech Services) | Only if Whisper is not downloaded/selected or you choose Phone speech | Your voice audio and language setting, processed per the service | The provider's privacy policy (for Google, Google's privacy policy) |
| Microsoft online read-aloud speech service (`speech.platform.bing.com`) | When Nasira or a practice drill reads text aloud | The sentence text, language and chosen voice (English or Urdu), sent over an encrypted WebSocket connection | Microsoft's privacy policy |
| Text-to-speech engine on your phone (usually Google Text-to-Speech) | If the online read-aloud service cannot be reached | The text and language setting | The provider's privacy policy |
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
| Do you have a server? | No. In the default mode messages go directly from your phone to a third-party AI service over HTTPS; in Local model mode they go only to the local server you configure. Your chats and progress stay on your phone |
| Are there ads? | No |
| Is there analytics or tracking? | No |
| Is my conversation saved? | Yes — locally on this phone only, so you can reopen chats and keep your progress. Clear it in Settings or uninstall the app; the developer never receives it |
| Does it work offline? | Lessons, review, typing, dictionary, grammar tools and the offline grammar helper work offline. Whisper dictation works offline once its model is downloaded. AI replies and neural voices need internet |
| What needs internet? | AI tutor replies, the neural read-aloud voices, and the one-time Whisper model download. Phone speech recognition may also need internet depending on your phone's service |
| Can I delete my data? | Yes — Settings → Clear conversation history, Settings → Reset all progress & chats, delete the Whisper model, or uninstall the app |
| Do you share data with third parties? | Only as needed to work: in Online AI mode the message and recent turns go to an AI service; the spoken text goes to Microsoft's read-aloud service; the model download request goes to Hugging Face; phone speech recognition is used only if selected or if Whisper isn't downloaded. In Local model mode, messages go only to the local server you run |
