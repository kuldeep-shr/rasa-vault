# Rasa

A pocket museum for the music, books, web series and movies that moved you. Rasa is a single HTML file with no build step. It needs no account: sign in with Google only if you want the same shelf on all your devices.

**Live demo:** [kuldeep-shr.github.io/rasa-vault](https://kuldeep-shr.github.io/rasa-vault/)

![Rasa's home page: the sign, the Listening Room with four music cards, and Rasu the pet on the dock saying good evening](docs/screenshot.png)

## Features

- **Four shelves, four rooms.** Music, Books, Web Series and Movies, each with its own colour. Each shelf's cards hang together in a room of their own: the Listening Room, the Reading Room, the Binge Lounge and the Screening Room, in the dock's order, newest first. A new card joins the others of its kind, and Rasu says which room it went to. A room's sign shows how many pieces it holds, their average rating and what the room feels like: the rasa most of its cards share. Every room ends with an empty frame, reserved for the next one. Tap it, or drop a photo on it, to add straight to that room. Under **All**, shelves with nothing on them yet wait under **Opening soon**.
- **Shelves of your own.** Into games, podcasts or sneakers too? **+ Shelf** on the dock, **+ Your own** in the card form or **A room of your own** under **Opening soon** opens a new shelf. Give it a name, an icon (any emoji) and a colour, or start from an idea: Games, Podcasts, Anime, Art, Places, Food, Comics or Poems, each with a room name of its own, like the Arcade or the Sound Booth. It gets a place on the dock and a room, and works everywhere the built-in four do: search, shared pictures, Hype it, Leave a card, My rasa and sync. **Edit ✎** on its room's sign renames it, changes its look or removes it. Removing a shelf never deletes a card: its cards move to the shelf you pick, and Undo puts everything back.
- **A world to dig in.** Behind the page is one slice of a block world, and scrolling down is digging down. Up top, 221B Baker Street faces Paris under your own sky: dark when it's dark where you are, with tonight's moon. Each shelf's room is dug into the rock and furnished for what it holds, and a shelf of your own gets its icon painted on the wall. Every card leaves a gem in the rock: tap one three times to dig it up, and Rasu reads its note back to you. Old media lie buried between the rooms, older the deeper, from a 2007 phone to a flute about 40,000 years old. At the very bottom is a painted cave wall where you can leave your hand. Lupin hides somewhere new each day, and Holmes, up on the grass, knows where to look. Your username seeds the rock, so nobody else has the same one. The page draws all of it itself, with no picture files.
- **Flip cards.** The back of a card holds your note and a five-star rating you can tap.
- **Covers that keep their shape.** Album sleeves get a vinyl record, posters sit on a film strip, and books get a spine and pages. Nothing is cropped.
- **One card per thing.** Start typing something that's already on your shelf and Rasa points to the card you have. Saving opens that card instead of making a second one. Titles match whatever the case, accents or punctuation, with or without a leading "The", "A" or "An". The same title by a different creator is a different thing, so two songs called "Hurt" can both stay.
- **Photos your way.** Upload, paste or drop an image onto a card, or let Rasa look one up when you save. Anything without a photo gets a poster made from its title.
- **A quick tour.** The first time someone opens Rasa, a short tour lights up each part in turn: adding something, flipping a card, the shelves, search, sharing, your rasa, leaving a card, the case files and the curator card. Each step is a line or two of plain words with Back and Next, and ✕ closes it at any step. It never opens by itself again, and **Take a tour ✦** under the sign or the `?` key brings it back.
- **Rasu.** A small pet on the dock that follows your cursor, reacts to what you do and naps when you go quiet. Below the grass, Rasu wears a miner's helmet.
- **Share my shelf.** Turns the shelf you're looking at into a picture sized for Stories, with your six highest-rated cards and their covers, ready to share or save. It's drawn on your device.
- **Hype it.** Turn any card into a poster for Stories, styled like a streaming ad. Instead of a crossed-out price, it crosses out "just a song" (or book, show or movie) and highlights what it really is to you: its rasa, like *pure wonder*, or a verdict from its stars, like *an obsession*. Find it on the back of every card. It's drawn on your device.
- **Leave a card.** In the *Holmes & Lupin* serial, the gentleman thief signs his calling card *Paul Sernine*: every letter of *Arsène Lupin*, in the wrong order. **Leave a card 🎩** does the same with a piece's title: press it in the top bar and pick a piece, or press it on the back of any card. It makes an engraved calling card, with the letters scrambled and a few clues: the shelf, the rasa it left you with, the creator's initials and your stars. Send it as a link. Whoever opens it puts the letters back in order, by tapping tiles, typing them or typing the whole title, against a clock: Holmes needed 11 minutes, and Lupin bet on 12. **Ask Watson** puts one letter in place. Solving it stamps the card *Faster than Holmes*, *Lupin loses his bet* or *Lupin wins his bet*. Then they can hang the piece in their own museum or leave a card back. A piece from a shelf of your own brings that shelf's name, icon and colour along, so a friend without it can still hang the piece. The link never carries your note. The riddle sits after the `#`, so it never reaches a server or the visit counter.
- **Case files.** *Holmes & Lupin* is a mystery in chapters, and **Case files 🕵️** in the top bar (or the `C` key) is where it's read. Each chapter is a manila folder pinned to a cork board, tied to the next with red string, with a polaroid of evidence that never gives the answer away. The chapter still to come is an envelope sealed in red wax: knock on it and Lupin answers. Opening a folder lays the chapter out on Watson's paper, with Lupin's cards engraved line by line, so they can be read down as well as across, and a red thread under the title bar that grows as you read. Reaching the end of a case marks it read; **New** on the button means the newest one, or the comic, isn't yet. The open case ends with its questions, a theory you can seal with your own initial in wax (it stays on your device unless you choose **Send my theory 📮**, and the next chapter breaks the seal), a one-time vote on its open question that shows how everyone voted, and a way to ask Rasu's postcard to say when the next case opens. Any case can be sent as a link (`#case-2` opens that case, `#cases` the board) or hung in your museum. A new chapter is one more entry in `CASES` in `index.html`.
- **The comic.** The same story in pictures, in a section of its own at the top of the case files (`#comic` opens it). It's built out of blocks, a page or two a chapter, with a caption that leads from each page to the next, a clue hidden on every one, and a way into the full case. The `←` and `→` keys turn its pages. A new page is a picture in `docs/cases/` and one more entry in `COMIC`.
- **What's your rasa?** In Indian art, *rasa* is the feeling a work leaves in you, and there are nine: love, laughter, sorrow, fury, courage, fear, disgust, wonder and peace. Tag each card with the one it left you with, in the card form or all at once under **My rasa ✦**. If a second feeling stayed behind (it made you laugh, then left you tender), the card form also takes an optional **aftertaste**: one more rasa, different from the first, shown under it on the back of the card. Once three cards are tagged, Rasa reads your rasa, the one most of their main rasas share, and draws it as a picture for Stories. The picture has a nine-petal lotus in the Natya Shastra's colours and three of the cards behind your rasa. Searching a rasa's name, like "karuna" or "wonder", finds the cards tagged with it, as their rasa or their aftertaste.
- **Your curator card.** A name and a username for your museum, under the sign. Rasa makes up a username for you, like `@velvet.vinyl` or `@moonlit.matinee`, and you can change both any time. Your shared pictures are signed with them.
- **Sync across devices (optional).** Sign in with Google from your curator card and every device you use shows the same shelf: cards, ratings, notes, rasas, photos and your curator card. Changes arrive within seconds, deleting a card deletes it everywhere, and two devices that each added the same thing end up with one card.
- **A postcard from Rasu.** Now and then a postcard arrives: your museum on the front, with three of your cards hanging on a gallery wall, and Rasu's note on the back, stamped with your rasa. Write your email on the address line and post it, and Rasu writes at most once a month, with a nudge when something new deserves a frame and news when the museum grows. Rasu asks once (after your first new card, or 45 seconds into your first visit), then on about one visit in three, at least two days apart, and never again once a postcard is posted. Signed in? Your Google email is already on it.
- **Feedback switches.** No form and nothing to type. Visitors switch on what feels true, like *I love Rasa* or *Make a phone app*, and send it to Rasu. Each knob is a sleepy face that wakes up and smiles when it's on. Beside them, two counters show how many curators Rasa has so far and how many have sent feedback.
- **Search, Surprise me and Undo,** plus keyboard shortcuts: `/` to search, `N` to add, `R` for a surprise pick, `S` to share, `L` to leave a card, `C` for the case files, `?` for the tour.
- Works on phones, supports the keyboard and respects reduced-motion settings.

## Run it

Open `index.html` in a browser.

For live reload while you edit:

```bash
npx live-server --port=5500
```

## Deploy

Rasa is one static file, plus the comic pages in `docs/cases/`, so any static host works:

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main`, root folder. On GitHub Free this only works while the repository is public. A private repository needs GitHub Pro or higher.
- **Netlify or Cloudflare Pages:** upload the folder.

Making this repository private on GitHub Free takes the site offline and turns Pages off. To bring it back, make the repository public again, then turn Pages on as above. Keep the same address: posted links point to it, and visitors who never signed in have their shelf stored in their browser under it, so on another address they'd start with an empty one.

On a new host, sign-in for sync only works once that domain is added to the Firebase project's authorized domains (see [Sync across devices](#sync-across-devices)).

## Where data is stored

Without signing in, everything stays in the visitor's browser: items, their own shelves, name, username, feedback answers, a hand left on the cave wall, whether the tour has been seen and Lupin found that day, and the case files read, sealed and voted on in `localStorage`, and photos in IndexedDB. Sealed theories never leave the browser, even with sync on, unless the visitor presses **Send my theory**. That posts the theory, the case number and the visitor's curator name or username to the `theories` collection, which nobody can read from the app. Each visitor has their own vault, and clearing site data clears it.

Every tab and window of the same browser shares that vault. A change made in one shows in the others straight away, and each change starts from the latest saved copy, so an older tab never writes over a newer one. Another browser or device has a vault of its own, unless you sync.

## Sync across devices

Sync is switched on by the Firebase web config in `SYNC` in `index.html`, and it's on in this repository. With an empty `apiKey` there's no sync button and nothing changes.

With the config in, sync is still off for each visitor until they press **Sign in with Google** on their curator card, or **Sync devices ☁** under the sign. Until then, the page loads nothing from Google, unless the visitor posts Rasu's postcard (see [Postcards](#postcards)).

Once signed in, the shelf is also kept in Cloud Firestore (in Mumbai, `asia-south1`) under that Google account, and every device signed in to the same account shows the same shelf. A device signed in to a different Google account has a shelf of its own, so the sync box shows which account each device uses. The browser keeps its own copy too, so Rasa still works offline and catches up when it's back. Signing out keeps the shelf on that device and stops syncing it.

Google doesn't allow signing in inside an app's own browser, such as the one LinkedIn or Instagram opens links in. There, the sync box offers to copy the link instead, so it can be opened in Safari or Chrome.

| What | Where in Firestore |
| --- | --- |
| Cards | `shelves/{uid}/items/{id}`: shelf, title, creator, rating, note, when it was added and when it last changed |
| Photos | `shelves/{uid}/photos/{id}`: the JPEG, made smaller when needed to fit Firestore's 1 MB limit |
| Curator card | `shelves/{uid}`: name and username |
| Shelves of your own | `shelves/{uid}/own/shelves`: each one's name, icon, colour, when it was added and when it last changed |

How devices agree:

- **The newest change wins, card by card.** A rating changed on one device and a note changed on another both survive, and every tab and device stays in step without writing back and forth.
- **A device that was offline doesn't overwrite newer changes.** It waits for the cloud's copy before sending anything, then sends only what's newer on that device.
- **Deleting a card deletes it everywhere.** A deleted card leaves a small note of when it went, so a device that still has the old copy doesn't bring it back. Undo brings it back everywhere.
- **One card per thing, across devices too.** If two devices each added the same thing before they synced, the two cards become one: the one with a photo, otherwise the older one. It also takes the other's creator, rating and note when it has none, and keeps both notes if they differ.
- **Shelves of your own follow the same rules.** The newest name, icon and colour win, and removing a shelf removes it everywhere. If two devices each open a shelf with the same name, it becomes one shelf. A card is never left without a room: if a device adds one to a shelf that was removed elsewhere, that shelf comes back.
- **Example cards** that nobody has touched never override a real change, and an example card removed on any device is removed everywhere.

Only the signed-in account can read or write its shelf, and a postcard's email can be added but never read back. These are the Firestore security rules:

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Each signed-in person can read and write only their own shelf
    match /shelves/{uid}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
    // Anyone can post an email from Rasu's postcard. Nobody can read, change or delete one from the app.
    match /letters/{id} {
      allow create: if request.resource.data.keys().hasOnly(['email', 'at'])
        && request.resource.data.email is string
        && request.resource.data.email.size() <= 254
        && request.resource.data.email.matches('[^@\\s]+@[^@\\s]+[.][^@\\s]+')
        && request.resource.data.at is int;
    }
    // Anyone can send in a sealed theory from the case files. Nobody can read, change or delete one from the app.
    match /theories/{id} {
      allow create: if request.resource.data.keys().hasOnly(['case', 'theory', 'by', 'at'])
        && request.resource.data.case is int
        && request.resource.data.case >= 1 && request.resource.data.case <= 99
        && request.resource.data.theory is string
        && request.resource.data.theory.size() > 0 && request.resource.data.theory.size() <= 280
        && request.resource.data.by is string
        && request.resource.data.by.size() <= 60
        && request.resource.data.at is int;
    }
  }
}
```

The Firebase settings in `SYNC` in `index.html` (API key, project ID and so on) are meant to be public. They only identify the project, and the rules above keep each shelf private.

A copy of Rasa should use its own Firebase project, on the free Spark plan:

1. Create a project in the [Firebase console](https://console.firebase.google.com).
2. Turn on **Authentication → Sign-in method → Google**, and add your site under **Authentication → Settings → Authorized domains**.
3. Create a **Firestore** database in production mode and publish the rules above.
4. Register a web app and copy its config into `SYNC`.

Leave `apiKey` empty to turn sync off.

## Postcards

Rasu's postcard asks for an email so the site owner can write now and then. The front shows the visitor's museum: their name or username, three of their cards (best rated first) and how many treasures it holds. The back has Rasu's note, a stamp in the visitor's rasa, and the address line.

When it shows up:

- **Never again once a postcard is posted** from that browser.
- **The first time**, a few seconds after the visitor saves their first new card, or 45 seconds into the visit, whichever comes first.
- **After that, on about one visit in three,** and at least two days after it was last shown. Each visit decides once, so reloading the page doesn't ask again.
- Only at a quiet moment: never over the card form, the tour or another window.
- A browser that can't keep anything in local storage is never asked, since it would be asked on every visit.

Posting sends only the email and the time it was posted, to `letters/{id}` in Firestore, through a small Firebase app of its own, so it never starts or stops sync. The rules above let anyone add one and nobody read, change or delete one from the app. The owner sees them in the Firebase console. Nothing about the email goes to GoatCounter, only that a postcard was shown or posted. Rasa doesn't send the letters; the owner does, at most once a month, and stops when someone replies "stop".

## Visit counts

Rasa counts a few things with [GoatCounter](https://www.goatcounter.com), so the site owner can see how it's doing:

| Count | When |
| --- | --- |
| A visit | The page opens. Also records where the visitor came from and their screen size. |
| `joined` | A browser opens Rasa for the first time. |
| `added-movie`, `added-book`, `added-music`, `added-series` | Someone saves a new item. Only the shelf is sent. |
| `added-own`, `shelf-added` | Someone saves a new item on a shelf of their own, and someone opens one. What the shelf is called is never sent. |
| `shared-shelf`, `saved-shelf` | Someone shares or saves a picture of their shelf. |
| `shared-hype`, `saved-hype` | Someone shares or saves a card's Hype it poster. Which card it is isn't sent. |
| `left-card`, `card-opened`, `card-solved` | Someone sends or copies a Leave a card link, someone opens one, and someone solves it. Which card it is isn't sent. |
| `case-files`, `case-1`, `case-2`, …, `case-1-read`, `case-2-read`, … | Someone opens the case files, opens a case, and reaches the end of one. |
| `case-comic`, `case-comic-read` | Someone opens the comic, and reaches the end of it. |
| `theory-sealed`, `theory-sent`, `case-sent` | Someone seals their first theory on a case, someone sends in a sealed theory, and someone sends or copies the link to a case or the comic. The theory itself never goes to the counter. |
| `goodnight-irene`, `goodnight-lupin`, `goodnight-cylinder`, `goodnight-hudson` | Someone votes on who said good night in Case Nº III. |
| `lupin-why-irene`, `lupin-why-wager`, `lupin-why-more`, `lupin-why-hudson` | Someone votes on why Lupin did all this in Case Nº IV. |
| `rasa-read`, `shared-rasa`, `saved-rasa` | Someone reads their rasa, then shares or saves its picture. Which rasa it is isn't sent. |
| `sync-on` | Someone signs in with Google to sync their shelf. |
| `postcard-shown`, `postcard-sent` | Rasu's postcard opens, and someone posts it. The email isn't sent. |
| `feedback-sent`, plus `feedback-love`, `feedback-easy`, `feedback-friend`, `feedback-app`, `feedback-shelves` | Someone presses **Send to Rasu**. One `feedback-sent`, and one count for each switch they turned on. Sending the same answers again from the same browser isn't counted. |

Only these plain numbers are sent. There are no cookies, and a title, note, shelf name, name, username or email is never sent. Browsers that send Do Not Track or Global Privacy Control aren't counted, except for feedback and votes, which are only sent when someone presses Send or casts a vote.

To see which platform brings visitors, tag your links, for example `https://kuldeep-shr.github.io/rasa-vault/?ref=instagram`. GoatCounter lists each tag as a campaign.

Counting is off while `STATS.code` in `index.html` is empty, and it only runs on `STATS.host`. A copy on another host counts nothing until you put in your own GoatCounter code and host.

To keep your own visits out of the numbers, open `https://kuldeep-shr.github.io/rasa-vault/#me` once in each browser you use, including the in-app browsers of Instagram, LinkedIn and the like, which keep their own storage. That browser then sends nothing at all, whichever link or network brought it, and Rasu confirms with "I won't count this browser ✓". Open `#me-off` to be counted again. It's only a flag in that browser's local storage, so clearing the site's data or using a private window brings counting back.

### Counters on the page

The feedback section shows two numbers, read from GoatCounter's public visitor counter when the section scrolls near:

| Counter | Read from |
| --- | --- |
| Curators so far | `joined` |
| Sent feedback | `feedback-sent` |

GoatCounter counts each as visitors, so they count browsers rather than people. They're cached for up to four hours, so the visitor's own first visit and first feedback are added on top. Reading them counts nothing.

The same counter shows how everyone voted in an open case, once you've voted: each answer's share of that case's counts (`lupin-why-*` for Case Nº IV), with your own vote added while it's under four hours old.

They only appear once the GoatCounter setting **Allow adding visitor counts on your website** is on. Until then the counter answers 403 and the section shows no numbers. Turning it on lets anyone read the count for any page or event on the site, not just these two.

## Photo lookup

When you save a new item without a photo, or press **Find photo** on the back of a card, Rasa searches once for cover art. It never searches while you type.

| Shelf | Sources, in order |
| --- | --- |
| Web Series | TVmaze, then the iTunes Search API |
| Music, Movies | iTunes Search API |
| Books | iTunes Search API, then Open Library |
| Podcasts (a shelf of your own) | iTunes Search API |
| Anime (a shelf of your own) | TVmaze, then the iTunes Search API |

Other shelves of your own have no lookup, so nothing is sent for them. Their cards get a poster made from the title until you add a photo.

Apple's search starts in your country's store and falls back to the US store. A result is used only when its name matches the title you typed, so a store that doesn't carry a title can't give you another one's cover. If nothing matches, Rasa makes a poster from the title.

Only the title and creator are sent, and only on that press. No API keys are needed. Images are resized to 1200px and stored in the browser. To turn lookups off, set `AUTO_PHOTOS = false` in `index.html`.

## Contributing

Issues and pull requests are welcome. The whole app lives in `index.html`: styles at the top, markup in the middle and the script at the bottom. Please keep it free of build tools. The only outside code is the Firebase SDK, which loads from Google's CDN when someone signs in to sync or posts Rasu's postcard.

Never commit credentials or anyone's personal details. To report a security problem, see [SECURITY.md](SECURITY.md).

## Credits

Cover lookups use the [iTunes Search API](https://performance-partners.apple.com/search-api), [TVmaze](https://www.tvmaze.com/api) (data licensed CC BY-SA) and [Open Library](https://openlibrary.org/developers/api). Sync uses [Firebase](https://firebase.google.com) Authentication and Cloud Firestore. The typeface is [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk).

## License

[MIT](LICENSE) © 2026 Kuldeep Sharma
