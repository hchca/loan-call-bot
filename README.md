# Loan Call Bot — Android App

A native Android app: import a CSV of customers, tap "Start Calling", and it
places automated Twilio voice calls to each one, speaking a Gujarati loan
reminder (name, amount, due date).

## What it does
1. **Import CSV** — pick a file with columns: `name, loan_amount, due_date, mobile_number`
2. **Twilio Settings** — enter your Twilio Account SID, Auth Token, and From Number (saved on-device)
3. **Start Calling** — loops through the list, places one call at a time via the Twilio REST API, and shows live status (Calling.../Call placed/Failed) next to each customer

## How to build it (free, no Android Studio) — GitHub Actions

You don't need Android Studio to get an APK. This project includes a
GitHub Actions workflow (`.github/workflows/build-apk.yml`) that builds it
for you in the cloud, for free:

1. Create a free GitHub account at https://github.com if you don't have one
2. Create a new **public or private repository** (e.g. `loan-call-bot`)
3. Upload the entire contents of this `android_app` folder to that repo
   (drag-and-drop on the GitHub website works, or use `git push`)
4. Go to the **Actions** tab in your repo — the workflow runs automatically
5. When it finishes (a few minutes), click into the run → scroll to
   **Artifacts** → download `app-debug-apk`
6. Unzip it — that's your installable `app-debug.apk`
7. Transfer it to your Android phone and tap to install (you'll need to
   allow "install from unknown sources" the first time)

This is completely free — GitHub gives every account free build minutes.

## Alternative: build it yourself with Android Studio

1. Install [Android Studio](https://developer.android.com/studio)
2. Open Android Studio → **Open** → select the `android_app` folder
3. Let Gradle sync (it will download dependencies automatically)
4. Connect a device or start an emulator
5. Click **Run ▶**

No Android SDK is available in this chat environment, so the app hasn't been
compiled here — building it requires Android Studio on your own machine, but
the project is complete and ready to open.

## Project structure
```
android_app/
├── app/
│   ├── build.gradle              # app dependencies
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/loanreminder/callbot/
│       │   ├── MainActivity.kt       # UI, CSV import, call loop
│       │   ├── Customer.kt           # data model
│       │   ├── CustomerAdapter.kt    # list UI
│       │   └── TwilioClient.kt       # Twilio API + Gujarati message
│       └── res/
│           ├── layout/                (screens)
│           └── values/                (strings, theme)
├── build.gradle                  # project-level
└── settings.gradle
```

## Important: security note
Your Twilio Account SID and Auth Token are entered in the app and stored on
the device (SharedPreferences), and the app calls the Twilio API directly.
That's fine for your own personal/internal use, but:
- Anyone with access to the unlocked phone or a rooted device could
  potentially extract the Auth Token.
- If you ever distribute this app to other people, don't ship your Twilio
  credentials with it — instead, route calls through your own backend
  server (like `loan_call_bot.py` from earlier) so the Auth Token never
  lives on end-user devices.

## Compliance reminder
Automated loan/debt reminder calls are regulated in most places (calling
hours, consent, do-not-call lists, required disclosures — e.g. TRAI/DND
rules in India). Check what applies to your business before calling real
customers.

## Customizing
- **Message wording**: edit `buildGujaratiMessage()` in `TwilioClient.kt`
- **Voice**: change `SAY_VOICE` in `TwilioClient.kt` (options listed in comments)
- **Delay between calls**: change `delayBetweenCallsMs` in `MainActivity.kt`
