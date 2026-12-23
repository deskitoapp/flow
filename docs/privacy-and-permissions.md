# Deskito Flow: privacy and permissions

Deskito apps work on your device. There is no Deskito account, no advertising, no tracking and no analytics, and no usage data is collected. This page lists exactly what the app can access and why.

## Network

The Android app has no internet permission. Files are opened and saved where you choose.

```mermaid
flowchart LR
  you(["You"]) --> app["Deskito Flow<br/>on your phone or PC"]
  app --> files[("Files on your device<br/>PDF · exports · backups")]
  app -.-x|"no network permission"| net(("Internet"))
```

## Android permissions

| Permission | Why |
| :--- | :--- |
| **POST_NOTIFICATIONS, RECEIVE_BOOT_COMPLETED** | For task reminders, restored after a restart. |
| **READ_EXTERNAL_STORAGE** | To open project files on older Android versions. |

You can check them on your phone in **Settings → Apps → Deskito Flow → Permissions**, or in the "About this app" section of the Google Play listing.

## Where your data is stored

- **Android:** in the app's private storage, readable only by the app.
- **Windows:** `%LOCALAPPDATA%\…\Data\projects (the app's own data folder in your user profile)`. The program itself is installed separately, so updating or uninstalling keeps your data. Delete this folder to reset the app.
- **Stored as:** On the device, in open formats (project XML, `.flow.json`, CSV, ICS, HTML).

## What is never collected

- No account, e-mail or phone number.
- No analytics, crash reporting or advertising identifiers.
- No contacts, location or call logs.

Full policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy). Questions: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com).
