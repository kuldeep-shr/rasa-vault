# Security policy

## Supported versions

Rasa has no numbered releases. Only the latest version on `main` is supported.

## Reporting a vulnerability

This repository is public, and so are its issues. Open an issue that says only that you've found a security problem, without any details, and you'll be asked for them somewhere private. Then please include:

- what you found, and what someone could do with it
- the steps to reproduce it
- the browser and device you used

Leave out real passwords, keys and other people's data, even as examples.

## How Rasa protects data

- Without signing in, a shelf stays in the visitor's own browser.
- With sync on, a shelf is also kept in Cloud Firestore, where the security rules let only that Google account read or write it. Postcard emails and sent theories can be added from the app but never read back. The rules are in the [README](README.md#sync-across-devices).
- The Firebase web config in `index.html` identifies the project and isn't a password. The rules are what keep data private, so any change to them needs a careful review.
- A riddle link from **Leave a card** is lightly scrambled, not encrypted. It never carries the card's note.
