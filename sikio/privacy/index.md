---
title: Sikio privacy policy
permalink: /sikio/privacy/
---

# Sikio privacy policy

Effective 24 December 2026.

Sikio is an app for reading and listening to your own books: audiobooks, ebooks, PDFs, comics and magazines that you keep in folders on your phone or on servers you choose. This policy explains what happens to your information when you use it.

## The short version

- Sikio has no account, no advertising and no analytics of its own. The publisher of Sikio receives nothing about you or your books, unless you write to them yourself.
- Your books, reading places, highlights, notes, bookmarks, words, journal and listening history stay on your phone, unless you choose to send them somewhere (your own sync folder, your own server, a backup file, a file you export).
- Some features use Google software that may send Google basic usage information. They are listed below, with what each does.

## What Sikio keeps on your phone

Sikio stores, in its own private storage on your phone:

- the list of folders and servers you added, and what it found in them (titles, authors, covers, chapters);
- where you are in each book, your bookmarks, highlights, notes, tags, journal entries, saved words, character notes and reading and listening times;
- your settings, and the authors you follow;
- passwords, keys and certificate names for your servers, encrypted with a key kept in Android's secure key store;
- copies of books you choose to keep on the phone, audiobooks Sikio makes from your ebooks, transcripts and text Sikio recognises, and caches, such as the next hour of an audiobook you are streaming.

Sikio reads your book files where they are and does not change them. Android's own backup of Sikio is turned off; Sikio's backup and export features write files only where you pick.

## When information leaves your phone

Only in these cases, and, apart from checking for updates of Sikio, only when you use the feature:

- **Your own folders and servers.** Sikio connects to the folders, WebDAV, SMB, FTP, SFTP, Audiobookshelf, OPDS, calibre and KOReader sync servers you add, using the sign-in details you give it. If you sign in to an Audiobookshelf server with OpenID, that happens in your browser on the page your server names; Sikio gets only the sign-in your server gives it, not your password.
- **Sync.** If you turn sync on, your reading and listening places, highlights, notes on them and bookmarks, with the books' titles and your phone's model name, are written to a sync file in the folder or server you choose. A KOReader sync server is sent your place in each book you read, a code that identifies the book, and a name for your device that includes its model.
- **Audiobookshelf.** For books on an Audiobookshelf server you added, Sikio keeps that server up to date as you go: your listening and reading places, which books you finished, your listening bookmarks and how long you listened.
- **Book details.** If you ask Sikio to look up a book's details or cover, it sends the book's title, author and ISBN (nothing else about you or the book) to Open Library (openlibrary.org), run by the Internet Archive. If you turn on "Find missing covers and details online", which is off at first, it does this by itself after a scan for books with no cover or author.
- **Free catalogues.** If you browse the free catalogues in Sources (such as Project Gutenberg, Standard Ebooks, LibriVox and the Internet Archive), Sikio sends them what you search for and downloads their listings and the books you choose from those sites. If you follow authors, Sikio fetches the lists of newest books from Project Gutenberg, Standard Ebooks and LibriVox about once a day and looks for the names on your phone; this check does not send the names. Opening an author's books from that page searches the catalogue for the name. Sikio's backup file includes the authors you follow.
- **Reading aloud.** Sikio's own voices work entirely on your phone. With your phone's own voice, which Sikio uses until you pick another, the text being read is given to your phone's text-to-speech app. Some of those voices are marked "online": they send that text to the company that makes them, under that company's privacy policy.
- **Search the web.** If you choose "Search" on selected words, Sikio opens your browser with those words on DuckDuckGo.
- **Casting.** If you cast a book to a Chromecast, the phone streams the book to that device on your home network. Casting uses Google's Cast software (see below).
- **Your watch.** If you copy a book to a Wear OS watch, the book and your listening place go to your watch through Google Play services.
- **Sending files from a computer and calibre.** These open a connection on your home network only while their screen is open. calibre is told your phone's model, which books it sent you before and, if you fill in columns for them, which you finished and when you last read them.
- **Updates of Sikio.** Only in the version you download from Sikio's own address, not the one from Google Play: when you open it, again after some hours if you keep using it, and when you tap "Check for updates", Sikio asks that address (updates.medisworld.com) whether there is a newer version, and downloads it if you choose Install. It sends nothing about you, your phone or your books. As with any web page, the server sees your internet address; it runs on Cloudflare's network.
- **Feedback.** If you choose "Send feedback", Sikio opens your own email app with a message to the publisher. Only Sikio's version, the Android version and the phone's model are filled in. Nothing is sent unless you send the email yourself, and you can change or delete anything in it first.

Sikio never sells, rents or shares your information with anyone.

## Google software inside Sikio

- **Google Cast SDK** (casting to a Chromecast) and **Google Play services** (watch connection) are Google's software. Google may collect information about how they are used, under Google's privacy policy: https://policies.google.com/privacy.
- **Google ML Kit** reads the lettering in comics and translates it, on your phone. Your pages and their text are not sent to Google. ML Kit may send Google basic usage and performance information (for example which feature ran and how long it took). Translation language files are downloaded from Google the first time you use a language, after you agree.

Speech recognition for read-along and transcripts, and making an audiobook from an ebook in one of Sikio's voices, run entirely on your phone, with models built into Sikio.

## Permissions

Sikio asks for a permission only when you turn on the feature that needs it:

- **Microphone**: to record voice notes on a bookmark. Recordings stay on your phone.
- **Notifications**: to show the player and the progress of long tasks, and to tell you about new books by authors you follow or new issues of a series.
- **Local network**: to reach your own servers, Chromecast and computers at home.
- **Sleep data (Health Connect)**: read only, to mark where you fell asleep in an audiobook. Sikio never writes health data and never sends it anywhere.
- **Install unknown apps** (only in the version you download from Sikio's own address): to install an update of Sikio after you choose Install.

You can turn each of these off in Android's settings at any time.

## Children

Sikio is not directed at children and does not knowingly collect information from anyone, including children.

## Deleting your information

Everything Sikio keeps is on your phone. Clearing Sikio's storage or uninstalling it removes it. Copies you made yourself (sync files, backups, exports, books on your servers) stay where you put them, and so does what your own servers were sent; you can delete those there.

## Changes

If this policy changes, the new version will be published at the same address with a new date, and Sikio will point to it from its Privacy row.

## Contact

Sikio is published by NanasiPapasi. Questions about this policy or your information: nanasipapasidev@gmail.com.
