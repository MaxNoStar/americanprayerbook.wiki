# FAQ and Troubleshooting

The questions most often met in using the book, with their answers. Where an
answer is given at more length elsewhere, the page is named.

## The office

### It is after midnight, and the book still opens on Evening Prayer.

That is intended. Until three in the morning the book opens on the evening's
office, so that Evening Prayer said late is not taken for the next morning's.
Morning Prayer begins at three in the morning, and Evening Prayer at four in the
afternoon. See [The Daily Office](The-Daily-Office#which-office-opens).

### The office did not move on when the hour changed.

An office that is open is never changed while it is being read. It moves on to
the office of the hour when the Office tab is chosen again, or when the book is
opened after an hour or more away. A day chosen on purpose from the kalendar
stays where it is.

### The title of the office names a Sunday, though today is a weekday.

On a weekday the title is the name of the week, which is the Sunday before, since
the collect of the Sunday serves for the days that follow it. A red-letter day
has its own title. See
[The Kalendar and the Church Year](The-Kalendar-and-the-Church-Year).

### There is no Confession or Absolution.

When **Say the shorter office** is on, the office passes from the Sentence to
the opening versicles on every day, omitting the Exhortation, Confession and
Absolution and deferring the Lord's Prayer until after the Creed. When only the
Absolution is absent, **Said by a lay reader** is on, and a collect is said in
its place. Both are in the settings. See
[The Shorter Office](The-Shorter-Office) and
[The Litany and Other Prayers](The-Litany-and-Other-Prayers#the-lay-reader).

### Only one psalm is given.

The shorter office says the first of the psalms appointed, as the rubrics allow.
Turn off **Say the shorter office** in the settings to have them all. See
[The Shorter Office](The-Shorter-Office).

### The lessons are not those in a printed copy.

The book has three tables of lessons, chosen under **Daily lessons**. The
American table is the revision of 1945, which is the one printed in copies of the
1928 book from that year on; an older printing will have the earlier table. The
1662 and 1871 tables follow the civil year, and so give different lessons
altogether. See [Lessons, Psalms and Propers](Lessons-Psalms-and-Propers).

### The date at the top does not open the kalendar, and the saints' days are gone.

The month sheet and the lesser saints belong to the devotional kalendar. Turn on
**Devotional kalendar** in the settings, as it is at first. The red-letter days
of the 1928 book are kept either way. See
[The Kalendar and the Church Year](The-Kalendar-and-the-Church-Year).

## Offline

### A lesson or a psalm "could not be loaded".

The offices themselves are part of the book, but the Bible, the Psalter, the
Homilies, the Confessions and the Readings are saved as they are read. Away from a connection, a
text that has not yet been read cannot be shown, and the book says that it "may
not be saved for offline use yet". To have everything at hand, open the settings,
go down to **Offline**, and choose **Save everything for offline** while there is
a connection. See [Offline and Updates](Offline-and-Updates).

### The settings say that saving for offline use is not available here.

Saving needs a browser that supports service workers, on a page served over https
or from localhost. The browsers built into other apps, such as those that open a
link inside a mail or social app, often do not allow it. Open the page in Safari
or Chrome itself.

### After **Clear**, the book still opens without a connection.

**Clear** removes only the saved texts: the Bible, the Psalter, the Homilies, the
Confessions and the Readings. The offices, the settings and the prayer lists are
kept, so the office still opens, and the texts are saved again as they are read.

## Updates

### A notice says that a new version is ready.

The book looks for a new version once a day. **Reload with the new version**
loads it at once; **Later** leaves the present one, and the new version is not
offered again until the next is ready. It may always be loaded from
**Settings → Updates**. An update keeps the settings, the prayer lists and
everything saved for offline use. See
[Offline and Updates](Offline-and-Updates#updates).

### The notice did not come while I was reading.

It waits while the settings or the reader are open, so as not to interrupt them,
and comes when they are closed.

## Devices

### The icon on the Home Screen is not the cross.

An icon added before the cross was drawn keeps its old picture. Delete it, and
add the book to the Home Screen again. See
[Getting Started](Getting-Started#adding-it-to-the-home-screen).

### On an iPhone, Add to Home Screen is not offered.

The browsers built into other apps, such as a mail or social app, do not offer
it. Open the page in Safari itself, and use the Share button. See
[Getting Started](Getting-Started#adding-it-to-the-home-screen).

### Opening `dist/index.html` from a build shows nothing.

Browsers block modules, `fetch` and service workers on the `file://` scheme. Serve
the build instead, with `npm run serve`. See
[Building from Source](Building-from-Source).

## Anything else

A slip in a text, a lesson on the wrong day, or anything that does not work as
this wiki says, may be reported at the repository's
[issues](https://github.com/MaxNoStar/americanprayerbook/issues). It helps to
give the date, the office, the device and the browser.
