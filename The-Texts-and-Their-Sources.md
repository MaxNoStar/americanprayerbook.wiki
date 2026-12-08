# The Texts and Their Sources

Every text in the book is in the public domain in the United States. Each was
published before 1931, or was given to the public domain by those who made it.
This page says where each came from, and how it was made ready.

## The Prayer Book

| Text | Source |
| --- | --- |
| Morning and Evening Prayer, the collects, the Litany, the Penitential Office and the prayers | The Book of Common Prayer of 1928, from the copy at justus.anglican.org |
| The Calendar, the Tables of Feasts and Fasts, and the Tables of Precedence | The same book |
| The Psalter | The Coverdale Psalter, as printed in the 1928 book, with the Latin titles of the psalms |
| The Articles of Religion | As printed in the 1928 book, with Article XXI omitted as it is there |

The tables were read from the pages as they are laid out, and not from the
text drawn out of them by machine, which mixes up their columns. Two other
transcriptions on the web were compared with the text by machine, and the slips
found on every side are recorded in the notes kept with the code.

## The tables of lessons

| Table | Source |
| --- | --- |
| The American table | The revision of 1945, printed in 1928 Prayer Books from that year on, and read from the page images |
| The table of 1662 | The original Table of Lessons of 1662, which follows the civil year |
| The tables of 1871 | The Revised Tables of Lessons set out by Act of Parliament in 1871 and printed in later 1662 books. The copy used had typing slips, and these were corrected by hand, cell by cell, from the table's own pattern |
| The proper lessons and psalms | The 1928 and 1662 books, as chosen in the settings |

The American table is the one carried in Prayer Books from 1945 on, and not the
table printed in 1928, which was in use only until 1944. The settings say so in
as many words. See [Lessons, Psalms and Propers](Lessons-Psalms-and-Propers).

## The Bible

| Translation | Source |
| --- | --- |
| King James Version | The Authorized Version, with the Apocrypha, from eBible.org |
| World English Bible | The British Edition, with the Apocrypha, from eBible.org. It reads "the LORD" for the divine name, as the King James Version does, and uses British spelling |

Both were taken from eBible.org's USFX files, and divided into one file for
each book. See [The Bible](The-Bible).

## The Hymnal

The Hymnal of 1916, the words of its 563 hymns in 80 sections, with the names of
the tune and the author. The music is not included. See
[The Hymnal](The-Hymnal).

## The Homilies

The two Books of Homilies, in the authorised edition of 1687, from the
transcription made by the Text Creation Partnership of Early English Books
Online (EEBO-TCP, text A32977). The Partnership has given its transcriptions to
the public domain (CC0). See
[Articles, Homilies and Confessions](Articles-Homilies-and-Confessions).

## The Confessions

| Confession | Source |
| --- | --- |
| The Augsburg Confession, 1530 | The English of the *Triglot Concordia* (St. Louis, 1921), from Project Wittenberg |
| The Scots Confession, 1560 | The historic English text |
| The Heidelberg Catechism, 1563 | The English of Philip Schaff, *The Creeds of Christendom*, vol. III (1877), from the Christian Classics Ethereal Library |
| The Canons of Dort, 1619 | The historic English text |
| The Westminster Confession of Faith, 1647 | The historic English text |
| The Westminster Shorter Catechism, 1647 | The historic English text |

## The Readings

All 154 Readings are taken from translations or editions published between
1825 and 1909. 86 were taken from the Christian Classics Ethereal Library
(ccel.org), and 68 from the Internet Archive (archive.org). Each Reading names
its translator, its edition and its site at the end.

| Edition | Readings |
| --- | --- |
| *A Select Library of the Nicene and Post-Nicene Fathers*, ed. Philip Schaff (New York, 1888–1895) | Augustine, Chrysostom, Leo, Gregory of Nazianzus and Cyril of Jerusalem |
| D. G. Hubert, *Sundays and Festivals with the Fathers of the Church* (London, 1901) | Ambrose, Augustine, Bede, Gregory the Great, Jerome and Peter Chrysologus |
| Calvin Translation Society (Edinburgh, 1845–1849) | Calvin, on the Psalms and on the Gospels |
| George Horne, *A Commentary on the Book of Psalms* (Glasgow, 1825) | Horne |
| J. M. Neale and R. F. Littledale, *A Commentary on the Psalms* (London, 1869–1874) | Neale and Littledale |
| *The Precious and Sacred Writings of Martin Luther*, ed. J. N. Lenker (Minneapolis, 1904–1909) | Luther |
| *Sermons on Several Occasions*, ed. Thomas Jackson (London, 1872) | Wesley |
| *Sermons for the Christian Year* (Oxford, 1875–1880) | Keble |
| *Sermons by Hugh Latimer*, Everyman's Library (London, 1906) | Latimer |
| *Parochial and Plain Sermons* (London, 1869) | Newman |
| Library of Anglo-Catholic Theology (Oxford, 1841–1843) | Andrewes |

See [Readings for the Office](Readings-for-the-Office).

## The pipeline

The scripts that made the texts ready are kept in the repository, under
`scripts/`, so that each step may be seen and repeated. Each reads its sources
from a folder that must be filled first, as its header explains. The JSON they
wrote is committed with the code, so none of them is needed to build the book.

| Script | What it made |
| --- | --- |
| `scripts/data/build-content.py` | The two Bibles, from eBible.org's USFX files, and the American table of lessons |
| `scripts/data/parse-1928-psalter.py` | The Coverdale Psalter of the 1928 book |
| `scripts/data/parse-1662-table.py` | The 1662 Table of Lessons |
| `scripts/data/parse-1871-table.py` | The 1871 Revised Tables. To run it again would undo the corrections made by hand |
| `scripts/ingest-homilies.py` | The Books of Homilies, from EEBO-TCP |
| `scripts/ingest-confessions.py` and `scripts/heidelberg_schaff.py` | The Confessions |
| `scripts/ingest-readings.py` | The Readings |

See [Building from Source](Building-from-Source).

## Tips

- If a text seems wrong, compare it first with a printed copy of the same
  edition, and then report it, with the page, at the repository's
  [issues](https://github.com/MaxNoStar/americanprayerbook/issues).
- The notes on the liturgical questions met in making the book, and how each
  was settled, are in `docs/liturgical-questions.md` in the repository.
