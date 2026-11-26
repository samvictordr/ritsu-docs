# ritsu! Privacy Policy

**Last updated: 27 November 2026**

ritsu! is a companion app for osu! players. It shows your osu! statistics,
tracks their history over time, and lets you add friends and compare
progress with them.

ritsu! is not affiliated with, endorsed by, or sponsored by ppy Pty Ltd, the
developer of osu!. "osu!" is a trademark of its respective owner.

---

## What we collect

### From your osu! account

When you sign in with osu!, ritsu! receives the following through the official
osu! API, with your consent, under the `public` and `identify` scopes:

- Your osu! user ID, username, and avatar URL
- Your country code and country rank
- Your performance statistics: pp, global rank, accuracy, play count, play
  time, level, ranked and total score, hit counts, and grade counts
- Your top plays, recent plays, and most-played beatmaps

ritsu! never receives your osu! password. Authentication happens on osu!'s own
website, and ritsu! only ever holds a revocable access token.

### Created by the app

- **A friend code** — a random 8-character code generated for you. Other
  users cannot look it up; they can only find you if you share it with them
- **Friendships** — who you have added, who you have blocked, and the status
  of those requests
- **Reports** — if you report another user, we store who reported whom, the
  reason, and any detail you write

### Crash reports

If the app crashes or hits an unexpected error, ritsu! sends a crash report to
Sentry so we can fix it. A report contains the error, a stack trace, your
device model, operating system version, and the app version. Crash reports
are configured to exclude your IP address, your osu! identity, and the
contents of network requests. Crash reports are stored by Sentry in the
European Union (Germany). ritsu! does not use Sentry for performance tracing,
screen recording, or analytics.

### Feedback you send

If you use **Send feedback** in Settings, ritsu! sends your message to Sentry,
along with your device model, operating system version, and the app version.
The form also has optional name and email fields; anything you type there is
sent with the message so we can reply, and nothing is filled in for you.
Feedback is stored by Sentry in the European Union (Germany), like crash
reports.

### What we do not collect

ritsu! does **not** collect, and has no ability to access:

- Your name, email address, phone number, or postal address (unless you
  choose to type a name or email into the feedback form)
- Your location
- Your contacts, photos, camera, microphone, or health data
- Advertising identifiers, ritsu! contains no advertising and no analytics
  or tracking SDKs
- Anything from your Spotify account, ritsu! never asks you to sign in to
  Spotify. It uses Spotify's public catalogue search under its own app
  credentials, so it has no access to your playlists, listening history, or
  account

ritsu! does not track you across other apps or websites.

---

## Where your data lives

**On your device.** Your statistics history, cached beatmaps and scores, and
your peak records are stored in a local database on your device. This data
never leaves your device. Authentication tokens are stored in the iOS
Keychain (or the Android Keystore).

**On our server.** Only the data needed for social features leaves your
device: your osu! ID, username, avatar URL, friend code, friendships and
blocks, and any reports you file. This is stored on Supabase (PostgreSQL),
hosted in Japan (AWS Tokyo region). Your osu! and Supabase session tokens
are never stored on our server.

If you never use the social features, the only thing stored on our server is
the basic account record created when you first sign in.

---

## Who we share it with

We do not sell your data. We do not share it with advertisers or data
brokers. There are no analytics or advertising SDKs in ritsu!.

Data is shared only with the services that make the app work:

| Service | What it receives | Why |
| --- | --- | --- |
| osu! API (ppy Pty Ltd) | Your access token | To sign you in and fetch your statistics |
| osu!track | Your osu! user ID | To refresh and fetch historical rank data |
| Supabase | Your account and social data | To host sign-in and friends |
| Spotify | Beatmap artist and title | To find the song behind a beatmap |
| iTunes Search API (Apple) | Beatmap artist and title | To resolve song names |
| Sentry | Crash reports (see above) | To find and fix crashes |

Other ritsu! users can see your username and avatar. Friends can also see
your public osu! statistics, which the app loads from osu! — the same
information already public on your osu! profile. Your friend code is visible
only to you.

---

## How long we keep it

Server-side data is kept until you delete your account. Local data is kept
until you clear the cache or uninstall the app.

---

## Your choices

**Delete your account.** Open the **Me** tab and tap **Delete account**.
This permanently and immediately erases your account record, friend code,
friendships, blocks, and reports from our server, and clears all locally
stored data. It cannot be undone. Your osu! account is unaffected.

**Clear local data.** **Me → Clear cache** erases the local database without
deleting your account.

**Revoke osu! access.** Signing out removes your tokens from the device. You
can additionally revoke ritsu!'s access at any time from your osu! account
settings at https://osu.ppy.sh/home/account/edit.

**Block and report.** You can block any user from their profile, which
removes any friendship and prevents further friend requests between you. You can also report a
user for harassment, an offensive username, cheating, or spam. Reports are
reviewed and actioned, which may include removing the account.

---

## Children

ritsu! is not directed at children under 13, and we do not knowingly collect
data from them. If you believe a child has provided us data, contact us and
we will delete it.

---

## Security

All network traffic uses HTTPS. Tokens are stored in the platform secure
enclave (iOS Keychain / Android Keystore). Server-side access is restricted
by row-level security policies so that users can only read and change the
rows they are party to.

---

## Changes

If this policy changes materially, the "last updated" date above will change

---

## Contact

Questions, data requests, or reports of abuse:
*samvictordr@outlook.com*
