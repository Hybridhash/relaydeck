# RelayDeck privacy policy

Last updated: 13 December 2026

RelayDeck is open-source software made by the RelayDeck contributors. This policy covers the
RelayDeck iPhone app and the RelayDeck companion that runs on your Mac.

## Summary

- RelayDeck does not collect, sell or share your personal data. We run no servers that receive it.
- The app has no analytics, advertising, tracking or crash reporting.
- Before pairing, RelayDeck can check the address you choose or automatically check a verified address again while the pairing screen is open. The server can see your network address and the time of the check. The check sends no credentials, pairing code, device label or terminal content. Your terminals, repositories and usage data stay between your iPhone and your Mac.
- You do not create an account with us.

## How the app works

The iPhone app connects to the RelayDeck companion on a Mac you own, usually over your own
Tailscale network. You approve each device on the Mac by typing the pairing code the device shows.

**What travels between your iPhone and your Mac:**
- From the Mac to the iPhone: terminal output, repository views and usage measurements.
- From the iPhone to the Mac: prompts, keystrokes, pasted text and pictures you choose to send.

The coding tools running on your Mac may use their own online services. Their own privacy
policies apply to that use. Do not send secrets you do not want those tools to receive.

## What the app stores on your iPhone

- **Pairing credentials and unsent drafts:** kept in the iPhone's secure storage (the Keychain).
- **Preferences and pinned items:** kept in the app's own storage.

**Log out** in Settings clears the credentials and drafts on the iPhone and asks your Mac to revoke
the phone's access. Deleting the app removes its own storage. Keychain items can outlast an app on
iOS, so log out first if you want them removed.

## Permissions

- **Photos:** used only when you choose a picture to send to an agent.
- **Clipboard:** read only when you paste.

The app asks for no other permissions.

## Sample workspace

The built-in sample workspace runs entirely on your iPhone with sample data included in the app. It
sends nothing anywhere.

## The Mac companion

The companion keeps its data on your Mac: pairings, sign-ins, usage history and settings.

Once a day it checks GitHub for a newer RelayDeck release by downloading a small public file and its
signature. GitHub sees your IP address and the time of the request, as with any download. No
account, terminal, repository or usage information is sent. You can turn this check off with
`[updates] check = false` in `companion.toml` or during `relaydeck setup`.

## Third parties

- **Tailscale** provides the private network between your devices, if you use it. Its own privacy
  policy applies.
- **GitHub** hosts RelayDeck releases. GitHub also hosts the issue tracker, if you choose to write
  to us there.

## Children

RelayDeck is a developer tool and is not directed to children.

## Changes

Changes to this policy are published in this file. Its history is public in the RelayDeck
repository.

## Contact

Open an issue at https://github.com/Hybridhash/relaydeck/issues. Report security problems as
described in [SECURITY.md](SECURITY.md).
