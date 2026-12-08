# Offline and Updates

The book is made to be prayed where there is no signal: on a train, in a
church with thick walls, or in the country. Once it is saved, it needs no
connection at all. When it is revised, it says so, and asks before it loads the
new version.

![The Offline section of the settings](https://raw.githubusercontent.com/MaxNoStar/americanprayerbook/main/docs/screenshots/settings-offline.png)

## What is on the device

| Part | When it is saved |
| --- | --- |
| The offices, the psalter, the kalendar, the collects, the hymnal, the rosary and the Articles | As soon as the book is first opened |
| The Bible texts, the Homilies, the Confessions and the Readings | Each as it is first read, or all at once with **Save everything for offline** |

The second part comes to about 13 MB. It is saved only when it is asked for,
so that a first visit on a phone does not spend the data unasked.

## Saving everything

Open **Settings** and go down to **Offline**. The line at the top says how
things stand.

| The line reads | It means |
| --- | --- |
| *The office is saved; scripture is not* | The offices may be said offline, but a lesson not yet read may not load |
| *Saving… 40%* | The texts are being saved, with a bar to show how far it has gone |
| *Ready to pray offline* | Everything is saved |

**Save everything for offline** saves the whole of the second part. When it is
done, the button reads **Everything is saved**. The download goes on if the
settings are closed, and the line beneath gives the room the book now takes on
the device.

**Clear** removes the saved texts, but not the offices, the settings or the
prayer lists. They are saved again as they are read.

The book also asks the browser to keep what it has saved, and not to remove it
to make room. If the browser agrees, the section says, *This device has been
asked to keep it.*

If the browser cannot save pages for offline use, the section says so: it needs
a browser that supports service workers, and a page served over https.

## Updates

![The Updates section of the settings](https://raw.githubusercontent.com/MaxNoStar/americanprayerbook/main/docs/screenshots/settings-updates.png)

The **Updates** section gives the number of the version, the date it was
made, and a short build number, which together say exactly which version is
running.

| Button or line | What it does |
| --- | --- |
| **Check for a new version** | Looks for a new version now. It reads **Checking…** while it looks |
| *You have the newest version.* | Nothing new has been published |
| *This device is offline. Try again once it is connected.* | There was no connection |
| *The site could not be reached. Try again later.* | The connection failed |
| *A new version is ready.* and **Reload with the new version** | A new version has been found. The button loads it at once |

## The daily notice

The book looks for a new version by itself once a day, and also when it is
opened afresh. A book kept on the Home Screen is mostly resumed rather than
opened, and without this it might go weeks without looking.

When a new version is found, a notice, **A new version is ready**, gives its
number and date and offers **Reload with the new version** or **Later**. It
waits while the settings or the reader are open, so as not to interrupt them.

If it is put off, it is not offered again for that version, and waits in
Settings, under **Updates**. Escape, or a tap outside the notice, also puts it
off.

## What an update keeps

An update keeps the settings, the prayer lists, and everything saved for
offline use. Any text that has been corrected in the new version is fetched
again, and the rest are left as they are, so an update does not mean another
13 MB.

There is no need to add the book to the Home Screen again after an update.

## Tips

- After **Save everything for offline**, try the book once in airplane mode,
  and open a lesson from the Bible tab, to be sure that all is well.
- A browser in private mode may refuse to save anything, and forgets what it
  has saved when the window is closed.
- In a browser without service workers, the newest version is loaded whenever
  the page is reloaded.
