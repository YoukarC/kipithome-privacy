---
title: Privacy policy - KipitHome
---

# KipitHome privacy policy

**Last updated: 15 October 2026**
**Publisher: Youkar.** Contact: YoukarC@hotmail.com

> This text describes what the app does. It is not legal advice.
>
> Also available in [Français](../) · [Nederlands](../nl/).

## In one sentence

KipitHome is a fully offline home logbook, on Android as well as on iPhone and
iPad. The app has **no server**, **no account**, and sends nothing by itself:
what you write in it only leaves your device if **you** take it out (export,
sharing, device backup — see below).

No code in the app sends your data, and the "App Privacy" label on the App
Store says "Data Not Collected".

The only communication the app makes is linked to the optional in-app
purchase, described below: it takes place with your system's store (Apple or
Google) and contains no data from your logbook.

## What stays on your device

Everything you enter: your homes, your equipment and their serial numbers,
your warranties and their dates, photos of invoices and rating plates, the PDF
documents you attach, your maintenance tasks and their due dates, your
consumables, your administrative deadlines, as well as your settings.

All of this is stored locally, in the app's private space, which other apps
cannot access. Uninstalling KipitHome erases this data from the device. Only
the copies you made yourself remain (exports, device backup — see "Backing up
your device") and, on iPhone and iPad, the backup passphrase, which the iOS
keychain may keep after an uninstall.

## Permissions, and why

### On Android

- **Notifications** — to warn you that maintenance is due or that a warranty
  is about to expire. Optional: the app works without it.
- **Device start-up** — to reschedule those same reminders after a restart.
  Without it, all your reminders would disappear on the first reboot.
- **Vibration** — the haptic feedback of notifications.
- **Fingerprint / biometrics** — the opening lock, if you turn it on, with
  fallback to the device PIN or pattern. The check is done by Android; the app
  only receives "that's fine" or "that's not fine". It never sees your
  fingerprint or your code, and KipitHome stores nothing biometric.
- **Storage, on Android 12 and earlier only** — a leftover from file-picker
  libraries, for versions of Android that did not yet have a system picker.
  From Android 13 onwards, it is no longer requested at all.

On Android, KipitHome requests **no access to your photo library**. This is a
distinction that matters: such a permission would let an app browse your
photos whenever it likes, without you knowing.

That is not what happens. When you add a photo, an invoice or a PDF, it is
Android's picker — a system app, not ours — that opens. You select a file
there, and Android gives us access to that one file only, for long enough to
copy it into the app's private space. We never see the rest.

This is also why the "camera" permission does not appear on Android:
photographing a receipt opens the system camera, which hands the image back to
us.

### On iPhone and iPad

- **Camera** — iOS asks for your permission the first time you photograph a
  receipt or a rating plate from KipitHome. You can withdraw it at any time in
  iOS Settings.
- **Existing photos** — they are chosen through the iOS photo picker.
  KipitHome only receives the photo you select. Depending on the iOS version,
  an access request may appear; in all cases, the app does not browse your
  photo library.
- **Face ID, Touch ID or device passcode** — the opening lock, if you turn it
  on. The check is done by iOS; the app only receives "success" or "failure".
  It sees neither your face, nor your fingerprint, nor your passcode, and
  KipitHome stores nothing biometric.
- **Notifications** — iOS asks for your permission, to warn you that
  maintenance is due or that a warranty is about to expire. Optional: the app
  works without it.

## In-app purchase (KipitHome Complete)

KipitHome Complete is a one-off, optional purchase. It is handled entirely by
Apple's App Store (iPhone and iPad) or by Google Play (Android).

Payment, account and receipt stay with Apple or Google, under their own
privacy policies. KipitHome sees neither your name, nor your email, nor your
payment methods: the app only receives confirmation that the purchase is
active, and saves it on your device.

"Restore purchases" queries the store again at your request. To do this, the
app contacts your system's store (Apple or Google). This is the app's only
communication, and it contains no data from your logbook.

## What the app does not do

There is **no account** to create: no email address, no password, no profile.
Nothing identifies you.

There is **no audience measurement**, no analytics tool, no automatic crash
report, no advertising identifier, **no ads**, and no third-party component
that would observe how you use the app. The app contains no library of that
kind.

Nothing is sold, rented, shared or passed on to anyone — not out of a
promise, but because there is no mechanism to do so.

## Your backups

The app can export your data to a file, so you can change phones or keep a
copy. This file can be **encrypted** with a passphrase of your choice:
AES-256-GCM, performed by the system's cryptography (CryptoKit on iPhone and
iPad, Android's own on Android), with a key derived by PBKDF2-HMAC-SHA256 with
120,000 iterations. Your passphrase is kept in your device's secure vault
(Keystore on Android, the iOS keychain — Keychain — on iPhone and iPad), never
in the app's data.

This passphrase cannot be recovered. If you lose it, the encrypted backup
becomes permanently unreadable — even by us.

As for this file, **you** decide where it goes: local folder, USB stick,
cloud, email. Once you send it elsewhere, it leaves the app, and the privacy
policy of the service you chose applies.

## Backing up your device

- **iPhone and iPad**: if your device's iCloud Backup is turned on (iOS
  Settings), it includes KipitHome's data, like that of other apps. It is
  made by Apple, under its own privacy policy; you can turn it off in iOS
  Settings.
- **Android**: the system's automatic backup is disabled for KipitHome.

## When the app opens something else

Some features hand over to another app on your device. Nothing is sent
without an action from you, and the policy of that app or service then
applies:

- **Official sources and resources**, and **links you have entered** (a
  product page, an online manual): opened in your browser.
- **"Report an error"** and **"Share feedback or an idea"**: open your email app with a
  pre-filled message (for an error: the rule concerned, the country, the date
  of the content). You read the message, edit it if you like, and you are the
  one who sends it.
- **Calling or writing to a service provider** whose details you have
  noted: opens your phone or email app to that contact.
- **Sharing or exporting** (backup, PDF, CSV export, photo): opens the
  system share sheet, and you choose the destination.

No content from your logbook is attached to error or feedback messages.

## Children

KipitHome is not aimed at children and knowingly collects no data about them.
As the app collects nothing at all, the question does not arise any
differently for them.

## Your rights

The GDPR gives you a right of access, rectification, erasure and portability
of your data. Here, these rights are exercised directly in the app, without
writing to us and without delay:

- **Access and rectification**: everything is displayed and editable in the
  app.
- **Portability**: the export feature produces a file you can take with you.
- **Erasure**: uninstalling the app deletes all of the data.

We hold no copy of your logbook data: we could neither give it to you nor
delete it for you, since we do not have it.

**Messages you send us.** If you write to us (feedback, error, question), we
receive your email address and the content of your message. They are used only
to reply to you and to improve the app, are never passed on to anyone, and are
deleted when the exchange is no longer useful, or sooner on simple request at
the address below.

## Maintenance sheets

KipitHome offers maintenance sheets — suggestions, whose frequency you
choose. When a subject is covered by regulations, the sheet points to the
official Belgian or French source, with the date on which that link was
checked. The app calculates no legal obligation or deadline, and does not
represent any authority.

This content may contain errors or may have changed. If in doubt, the
official source prevails. KipitHome is not legal advice.

## Changes

If this policy changes, the date at the top of the page is updated. As the app
cannot reach you, this is the place to look.

## Contact

YoukarC@hotmail.com
