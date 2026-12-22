# Privacy Policy

**Nasira's English Tutor** — an on-device AI study and notebook app for Android

- **App name:** Nasira's English Tutor
- **Package name:** `com.lfmpixel.lfm`
- **Developer:** Huzail Imran
- **Contact:** huzailimran6688@gmail.com
- **Effective date:** 23 December 2026
- **Last updated:** 23 December 2026

---

## The short version

Nasira's English Tutor keeps your notes, to-dos, journal, chats, memories and settings **on your own phone**. There is no account, no sign-up and no server operated by the developer. We never receive your data and cannot see it.

The app contains **no advertising, no analytics, no tracking and no automatic crash reporting**. AI answers are generated on your device by models stored on the phone.

The app uses the internet **only when you choose to use an optional feature**:

- downloading AI model files from Hugging Face;
- web search and reading pages you searched for, using a provider you choose;
- sending requests to your own server, if you turn on Edge mode;
- opening a link, map, share target or other app that you tap.

You can turn all network use off at any time with **Settings → Privacy → Offline**.

---

## 1. Who we are

Nasira's English Tutor is an independent Android app developed by Huzail Imran. The developer does not operate any backend service for the app and does not collect personal data from it.

If you have a privacy question or request, contact **huzailimran6688@gmail.com**.

---

## 2. What the app stores, and where

Everything the app saves is stored in the app's **private storage on your own device** (Android app-private storage). It is not backed up to the developer or transmitted anywhere by the app unless you explicitly enable one of the optional network features described below.

**Your content (you create or capture this):**

- Notes, ideas, to-do lists, journal entries, reminders and daily pages
- Chat conversations, voice conversation turns and answers
- Photos, documents, video frames or other files you choose to show the assistant, plus small image copies kept in the app's files for chat history
- Events and calendar details you ask the app to read or create
- "What Nasira's English Tutor knows": facts and conversation summaries learned on the phone
- Search queries, search results and which pages were read

**App records and settings:**

- Action history and undo information
- A local network log: the time, host, URL (with API keys blanked), a short label, any content sent such as search words or a file name, bytes received, and whether the request succeeded
- App settings, preferences, lock choices and voice choices
- Crash reports written to the app's private storage if the app closes unexpectedly
- Optional server address and API keys you save, such as a gateway key or a search provider key

**Calendar, contacts and alarms:**

- Calendar events created by the app are written to the app's own **on-phone calendar** by default unless you choose another calendar. If you choose another calendar, that calendar app or account provider handles the event under its own policy.
- Contacts access is optional and used on the phone only to warn you before a search query includes a contact's name. You can refuse contacts permission and keep using the app.
- Alarm and Do Not Disturb permissions are used only when you ask the assistant to set an alarm or change sound/Do Not Disturb settings.

**Where it lives:** in the app's sandboxed storage on your phone. Other apps cannot read it. Android cloud backup and device-to-device transfer are disabled for the app's data. Uninstalling the app removes its private storage. You can erase everything inside the app with **Settings → Privacy → Delete everything**.

---

## 3. What we do not collect

- **No account or login.** We never ask for your name, email or phone number.
- **No developer server.** Your notes, chats, memories, photos and voice are not uploaded to us.
- **No analytics or telemetry.** No usage events, screens, sessions or identifiers are reported.
- **No advertising.** No ad SDK, and no advertising identifier (GAID) is read.
- **No automatic crash reporting.** Crash reports stay on your phone and leave only if you tap Copy or Share.
- **No location access.**
- **No contacts upload.** Contacts are read only on the phone when you allow it, to warn about search queries.
- **No hidden sync.** Tool actions that write to another app (calendar, alarm, share target) are confirmed by you and belong to that app.
- **No third-party trackers, pixels or social SDKs.**

---

## 4. Permissions the app may request

The app asks for a permission only when a feature needs it. You can deny optional permissions and keep using the rest of the app.

| Permission | Why it is used |
|---|---|
| `INTERNET` | Only for optional network features: model downloads, web search and page reading, and your own server in Edge mode. |
| `RECORD_AUDIO` | Voice capture, Talk and speech recognition. Audio is processed on the phone by default; in Edge mode it goes to your own server. |
| `CAMERA` | The "Ask about this" viewfinder, photo/video capture and document scanning. Processed on the phone by default; in Edge mode it goes to your own server. |
| `READ_CALENDAR`, `WRITE_CALENDAR` | To read your calendar when you ask about your schedule, or add/move events you request. |
| `READ_CONTACTS` | Optional. Used on the phone only to check search queries for contact names before anything is sent. |
| `POST_NOTIFICATIONS` | Reminders, answers running in the background and download notices. |
| `USE_BIOMETRIC` | Optional app or journal lock through Android's biometric prompt. The app never receives your fingerprint or face data. |
| `USE_EXACT_ALARM`, `RECEIVE_BOOT_COMPLETED` | To deliver reminders at the requested time and restore them after a restart. |
| `SET_ALARM`, `ACCESS_NOTIFICATION_POLICY` | Only when you ask the assistant to set an alarm or turn Do Not Disturb on or off. |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_DATA_SYNC`, `FOREGROUND_SERVICE_SPECIAL_USE` | To keep model downloads and a requested answer running while the app is in the background. |

Photos and documents are picked through Android's system picker, so the app asks for no storage permission. Tapping a link or sharing content hands it to another app or browser that you choose; that app's privacy policy applies.

---

## 5. When the app uses the internet

All AI features are designed to work **on your device** after model files are downloaded. Network use is limited to the optional features below. Each is controlled in Settings, and **Settings → Privacy → Offline** turns all network use off.

### 5.1 Model downloads

When you tap **Download** in Settings → Models, the app downloads pinned LiteRT model and tokenizer files from **Hugging Face** (`huggingface.co` and its download CDN). The request includes standard connection information such as your IP address and technical device/network details, which Hugging Face handles under its own privacy policy. No personal content, notes or chats are sent. Downloads run on Wi-Fi only by default and start only when you tap Download or resume. You can import model files manually instead for a fully offline setup.

### 5.2 Web search and reading pages

Search is **off or asks first by default**. It goes to a provider you configure in Settings → Web search:

- **Wikipedia** (off until you turn it on);
- **Brave Search** or **Mojeek** using an API key you provide and keep on the phone; or
- **your own SearXNG** instance, which you control.

Before a query is sent, the app checks on the phone whether it contains personal words such as contact names, phone numbers, email addresses, street addresses or postcodes, and shows what will be sent with an option to edit or remove names. When you allow a search, the search words are sent to your chosen provider. The app may then fetch the top result pages from the websites that published them so it can answer from those pages. Those providers and websites receive your query and standard request information such as your IP address, and they handle it under their own privacy policies. Search sources open in your browser only when you tap them.

### 5.3 Edge mode — your own server (optional, off by default)

In Settings → **Your server**, you can point the app at a compatible server that **you** run on your own computer, home network or Tailscale tailnet. If you enable it, requests that would otherwise run on the phone—such as chats, prompts and tool actions, notes or snippets needed to answer, photos, documents, voice/Talk turns and read-aloud text—are sent to that server for processing. The app sends them directly from your phone to the address you configured; the developer does not operate that server and never receives a copy.

The server address and gateway key are stored on your phone; the key is kept encrypted with Android's keystore. A plain local-network address is not encrypted, so the app warns you and recommends a tailnet address or HTTPS. The operator of the server (you) is responsible for how it stores and processes those requests.

### 5.4 Network log

The app keeps a **local log** of every network request it makes, shown in **Settings → Privacy**. Entries include the time, host, full URL with API keys blanked, a short label, content sent beyond the address (for example search words or a file name), bytes received and whether the request succeeded, including failed or interrupted requests. You can review, export or delete this log inside the app.

---

## 6. Sharing, export and other apps

The developer receives nothing when you use these features:

- **Export all** creates a ZIP file with your notes, ideas, journal, to-dos, chats and a JSON copy of the app's data, saved to a location you choose. Models, pictures and settings are not included.
- **Share** or **Copy** sends the selected item—such as a note, crash report or network log—to the app or destination you choose through Android's share sheet.
- **Tool actions** can open a link, map, dialer, message compose screen, calendar or other app after you confirm. Some of those apps may sync with your accounts (for example, choosing a Google calendar or contacts), under their own policies.
- **Reminders, widgets, notifications and the Quick Settings tile** show your content on your device; they do not send it to us.

---

## 7. Data retention and deletion

We retain no data about you because we never receive it. On your device, data stays until you delete it:

- Delete individual notes, chats, memories or other items in the app.
- Use **Settings → Privacy → Clear chats** to remove chat history and stored chat pictures.
- Use **Settings → Privacy → Delete everything** to erase notes, journal, to-dos, chats, reminders, searches, the network log, action history, pictures, the queue, the app's own calendar and settings. You can also choose to delete downloaded models.
- Uninstalling the app removes its private storage.

Deletion on the device is immediate. There is no server-side copy held by the developer. Export first if you want to keep a copy.

---

## 8. Security

Your data is protected by Android's app sandbox, which prevents other apps from reading the app's private storage. Modern Android devices encrypt storage at rest and protect it with your screen lock. The app offers an optional biometric lock for the whole app or for the journal only, using Android's biometric prompt.

Your own API keys (such as a gateway key) are kept encrypted with Android's keystore. No system is completely secure: keep your device screen lock enabled, use a tailnet or HTTPS when connecting to your own server, and keep Android and the app updated. Because nothing is transmitted to the developer, there is no developer-side database that could be breached.

---

## 9. Children's privacy

Nasira's English Tutor is a general-purpose study, notebook and assistant app intended for a general audience and is not directed at children under 13 (or the minimum age required in your country). The developer does not knowingly collect information from anyone, of any age. Because the app does not send personal data to the developer, we hold no children's data to delete.

---

## 10. Your rights

Privacy laws such as the GDPR and CCPA give you rights to access, correct, export and delete your personal data. Because the developer holds none of your data, you exercise these rights directly on your device:

- **Access and portability:** use **Settings → Privacy → Export all** for a ZIP copy of your notes, to-dos, journal, chats and app data.
- **Correction:** edit or delete any item inside the app.
- **Erasure:** delete items individually, use **Settings → Privacy → Delete everything**, or uninstall the app.
- **Control over network use:** turn on **Offline**, switch search to Off, disable Edge mode, or deny optional permissions.

If you believe your data has somehow reached the developer, contact **huzailimran6688@gmail.com** and we will investigate.

---

## 11. International transfers

We do not transfer your data internationally because we do not collect it. If you choose to use web search, model downloads or Edge mode, the providers or servers you chose may process requests in other countries under their own policies.

---

## 12. Third-party services

The app bundles no third-party analytics, advertising or crash-reporting services. External services are involved only when you choose a feature:

| Service | When it is contacted | Governed by |
|---|---|---|
| Hugging Face (`huggingface.co` and its download CDN) | Only when you tap Download for a model | Hugging Face's privacy policy |
| Wikipedia | Only if you turn Wikipedia search on and search | Wikimedia's privacy policy |
| Brave Search or Mojeek | Only if you configure your API key and search | That provider's privacy policy |
| Your own SearXNG instance | Only if you configure it and search | You, as its operator |
| Websites in search results | Only when the app reads result pages for a search you allowed, or you open a source | Each website's policy |
| Your own Edge server | Only if you turn on Edge mode | You, as its operator |
| Google Play | App distribution and updates; optional device backup if you enable it in Android | Google's privacy policy |

---

## 13. Changes to this policy

If this policy changes, the updated version will be published in this repository with a new **Last updated** date. Material changes will be noted in the app's release notes. Continued use of the app after an update means you accept the revised policy.

---

## 14. Contact

**Huzail Imran**  
Email: **huzailimran6688@gmail.com**

---

## Summary

| Question | Answer |
|---|---|
| Do you collect personal data? | No |
| Do you have a server? | No; Edge mode connects only to a server you run yourself |
| Are there ads? | No |
| Is there analytics or tracking? | No |
| Does it work offline? | Yes, after models are downloaded or imported |
| What needs internet? | Optional model downloads, web search/page reading, and your own Edge server |
| Can I delete my data? | Yes — in the app, or by uninstalling |
| Do you share data with third parties? | Only when you choose an optional feature such as search, model downloads or Edge mode |
