# How protection works

[Русский](Security) · [Home](Home)

## In brief

- Open **Settings → Security** to use a PIN and, optionally, biometric unlock.
- **The additional PIN clears the local profile**, rather than merely hiding it. The main PIN cannot restore deleted data.
- Downloads remain unless you separately enable cleanup of the approved folder.
- This is an app lock, **not whole-profile encryption or a guarantee of irreversible erasure**.

**This feature is still in testing.** This guide covers the current implementation, including changes being prepared for a future build. Some options may be missing from your installed release. Security settings are currently exposed only in GitHub builds; the section is hidden in F-Droid builds.

Test the additional PIN only with a disposable profile and expendable test files.

## Main PIN and biometrics

Choose a PIN containing **6–12 digits**. It is used to unlock the app and authorize security changes. Biometric unlock is enabled separately through the system prompt. The main PIN remains available when biometrics are unavailable or cancelled.

The main and additional PINs must differ. Incorrect attempts introduce delays before another attempt is allowed.

The app locks when the screen turns off or the app goes into the background, including picture-in-picture mode. Background playback stops; returning to private content requires unlocking. Opening this guide in a browser may also send Slooop into the background.

While locked, window content is concealed and notifications should not expose message text. This cannot remove screenshots or notifications already saved by the system, another app or the user.

## What the additional PIN does

It is **not a second independent account** or a switch between two saved profiles. Entering the additional PIN on the unlock screen starts clearing the old local profile and opens an empty one. **Creating or changing that PIN does not itself start cleanup.**

Local data cleared includes:

- browsing and search history, and open pages;
- records of your own posts and replies, favorites, custom boards and communities;
- drafts, pending submissions and temporary attachments;
- caches, saved translations and the last video position;
- forum authentication and cookies, saved name/email and post-deletion passwords;
- proxy addresses and credentials, and internal diagnostic logs.

Background reply tracking is disabled. PINs, biometric settings, installed extensions, downloaded language models and allowlisted appearance/control preferences, including the player button layout, remain. This is not a promise to preserve every preference: account information, history and other private settings are reset.

**Posts on forums are not deleted.** Cleanup affects local app records, not published messages. The main PIN cannot cancel completed cleanup or recover the old profile.

## Downloads and the approved folder

Downloaded files and exported backups are **kept by default**. The exception is the separately enabled **“Delete contents of the download folder”** option.

This requires an additional PIN, main-PIN authorization and approval of the **exact folder** shown by the app. Entering the additional PIN then deletes **everything inside that folder**: files, subfolders, files created by other apps and backups stored there. The folder itself remains. Files outside it are not affected.

The target must be a local subfolder with persisted read/write access. Storage-volume roots and cloud folders are not supported. Selecting another download folder or restoring settings from a backup requires new deletion approval. After cleanup completes, persisted folder-access grants and cleanup consent are reset.

Files may remain if storage is disconnected or access is revoked. **Do not treat an error as successful cleanup.** Restore access to the same approved folder and retry; another folder cannot replace the original target.

Continuing without deleting remaining files requires the main PIN. It does not mean deletion succeeded: files can still remain in that folder.

## Screenshots, recording and casting

With app locking enabled, screenshots are blocked by default. **“Allow screenshots”** is a separate option requiring main-PIN confirmation.

**Temporary design-development exception:** in the current code for test builds **3.2.62–3.2.69**, this option allows capture of **all Slooop-owned screens and windows**, including PIN entry, confirmations and cleanup. Never capture real PINs, passwords or personal information. An earlier APK with the same version number may not contain this exception.

The current code ends this exception at **3.2.70**. Outside that exception, permission covers the unlocked app; PIN entry, security confirmations, locked windows and error recovery remain protected. This describes the current implementation, not a guarantee about unreleased versions.

The permission also affects recording and casting, but **does not override Android system restrictions**, enterprise policies, other apps or protected system dialogs. It does not disable PIN verification, app locking or background content concealment.

Saved screenshots and recordings are outside Slooop’s PIN protection and may remain after cleanup. Whether they are deleted depends on where they are stored. Files outside the approved folder are not automatically erased.

## Interrupted cleanup

Do not assume data was removed while the app reports an error. If internal cleanup is incomplete, normal access to the profile remains closed: restart the app and follow recovery instructions. An interrupted operation should resume rather than expose old data as a new profile.

External-folder failure is separate: the local profile may already be cleared while downloaded files remain. Restore access and retry, or explicitly continue without deleting them after main-PIN authorization. The short settings status is not a substitute for the operation’s actual result.

## Limitations and a forgotten PIN

The lock does not encrypt existing databases, files or the whole profile. It does not protect against a compromised system, root access, malicious input tools or an external camera. Separating PIN verification records from profile content does not turn the profile into an encrypted container.

Cleanup does not guarantee that flash-storage data cannot be recovered technically. Copies on forums, in the cloud, in other apps, in backups or outside the approved folder are not deleted.

There is no forgotten-PIN recovery. Clearing the app’s data destroys the local profile but does not itself confirm deletion of downloads or external backups. Never test cleanup with important data.

If locking was already enabled in an installed build, hiding its settings does not itself disable the lock or delete the PIN.

## Reporting a problem

For a vulnerability, follow the [private security-reporting instructions](https://github.com/andrewpozdnakov7-jpg/Dashchan_2/blob/master/SECURITY.md). Do not post real PINs, passwords, cookies, tokens or personal information in public issues, recordings or diagnostic archives.
