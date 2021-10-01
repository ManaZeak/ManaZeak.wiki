This article aims to explain how to properly organize your files, and how to tag them so you get the most out of *ManaZeak*. Here is the table of contents :

- [Folder structure](#folder-structure)
- [File structure](#file-structure)
- [File tagging](#file-tagging)
- [Full example](#full-example)

Those points describes the baseline tagging convention for modern compositions. For classical ones, refer to the last point after the Full Example.

# Folder structure

The folder structure is a central element that must be properly applied to embrace the full capabilities of *[ManaZeak](https://github.com/ManaZeak/ManaZeak)*. This is because some database information are directly inferred from this structure, which is why building the library requires extreme care. Here are the common guidelines :

- the main directory (the one that will hold audio files) must be composed of sub-directories named after the release artists name (literally the artists that released the albums). The release artist name case must be respected and all forbidden characters must be replaced with a hyphen (*i.e.* '**-**'). Preceding and trailing dots must be removed for the release artist folder ;
- each artist folder must be filled with sub-directories that are named after the artist's albums. Album names must be title case (each word begins with a capital letter) and forbidden characters must be replaced with an hyphen (*i.e.* '**-**'). Trailing dots must be removed. Those albums must be named with the pattern `%release dat% - %album title%` ;
- if an album contains between one to three tracks, the mention ` - Single` might* appear at the end of the album name ;
- if the album contains between 3 to 6 tracks, the mention ` EP` might* appear at the end of the album name.
*It must be suffixed only if the artist hasn't specified the release type. Otherwise, consider the original release type and ignore the two previous bullet points.

Here is a basic example of a properly formed directory structure following this naming convention.

```
+ MyLib
|--+ AC-DC
│  │--+ 1975-04-16 - T.N.T. - Single
|  |--+ 1976-13-07 - Highway To Hell EP
|--+ Metallica
|  |--+ 1982-12-21 - Kill'Em All
...
```

# File structure

Now that the library's skeleton is built, one has to fill it with audio files. These can be either audio files (*.mp3* or *.flac*) or images (*.jpg* or *.png*) :

- all albums folders may contain a *1000x1000* album art (preferably *.jpg*, since they are then embedded in tracks), named using the following pattern :
`%release artist% - %year% - %album title% - Front` ;
- all album folders must contain supported audio files (*.mp3* or *.flac*), named using the following pattern :
`%release artist% - %year% - %album title% - %disc number%%track number% - %artist% - %title%`.

*NB:*
- the `%release artist%` must be the same as the artist folder name ;
- if the title contains a featured artist/remix artist, the `%featuring%` or `%remixer%` must be retrieved from the `%title%` ;
- quotes or double quotes are strictly forbidden in title (must be replaced with '-'), so are nested parenthesis* ;
- if `%release artist%`, `%artist%`, `%featuring%` or `%remixer%` is composed of more than one name, they must be alphabetically ordered and comma separated (**, ** ).

**If you are a regex master, mp to clear this parenthesis restriction.*

Here is an example of properly named files, following this naming convention (this fictional case covers all the convention).
```
+ MyLib
|--+ AC-DC
│  │--+ 1975-04-16 - T.N.T. - Single
|  |  |--+ AC-DC - 1975 - T.N.T. - Single - 101 - AC-DC, Metallica - T.N.T. (feat. M, Nuno Bettencourt) (2Pac, Tao H Remix).flac
|  |  |--+ AC-DC - 1975 - T.N.T. - Single - Front.jpg
...
```

# File tagging

Images metadata do not require a specific tagging process. Audio file in the contrary must be properly filled with miscelaneous metadata to ensure the best experience in *[ManaZeak](https://github.com/ManaZeak/ManaZeak)*. Before filling the tags, here is a description of each [ID3](https://en.wikipedia.org/wiki/ID3) field used, and how to compose them :

| Vorbis | ID3 | Description | Syntax |
| ------ | --- | ----------- | ------ |
| `TITLE` | `TIT2` | `%title%` (feat. `%featuring%`\*) (`%remixer%`\* Remix) | The track title, including feat and remix if any |
| `ARTIST` | `TPE1` | `%artist%`\* or `%remixer%`\* | The artist that performs the track. The remixer artists if any |
| `DATE` | `TDRC` | `%year%` | The track release year |
| `ALBUM` | `TALB` | `%album%` | The track album title |
| `DISCNUMBER` | `TPOS` | `%disc number%` | The track disc number |
| `DISCTOTAL` | `TPOS`\*\* | `%total disc%` | The total disc count in the album |
| `TRACKNUMBER` | `TRCK` | `%track number%` | The track number relative to the disc number |
| `TRACKTOTAL` | `TRCK`\*\* | `%total track%` | The total track number in album |
| `PERFORMER` | `TOPE` | `%artist%`\* and `%featuring%`\* concatenation | It contains both the track artist and the featuring artist if any |
| `GENRE` | `TCON` | `%genre%` | Any [supported genres and styles](https://github.com/ManaZeak/ManaZeak/wiki/%5BADM%5D-Supported-genres-and-styles), `;` separated |
| `COMPOSER` | `TCOM` | `%artist%` (`%artist real name%`\*\*\*) \* | It contains the track artist, with the artist real name in parenthesis if any |
| `ALBUMARTIST` | `TPE2` | `%album artist%`\* | The album %release artist% |
| `PRODUCER` | `TPUB` | `%producer%`\* | The release's producer |
| `LABEL` | `TCOP` | `%label%`\* | The release's label |
| `LANGUAGE` | `TLAN` | `%country%`\* | The album artist origin\*\*\*\* |
| `COMPILATION` | `TCMP` | `%compilation%` | The compilation type\*\*\*\*\* |
| `RELEASEDATE` | `TDOR` | `%release date%` | The release day (YYYY-MM-DD) |
| `COVER` | `APIC` | `cover` | The album cover |

\* If more than one artist, separate them alphabetically ordered, semicolon separated ('**;** ')

\*\* Those tags doesn't exists in **.mp3** files : put the `%total disc%` at the end of the `%disc number%`, separated with a `/`, and put the `%total track` at the end of the `%track number%`, separated with a `/`

\*\*\* If more than one real name, separate them alphabetically ordered, comma separated ('**,** ')

\*\*\*\* Use the NATO trigram notation for the country (see [List of NATO country codes](https://en.wikipedia.org/wiki/List_of_NATO_country_codes))

\*\*\*\*\* The compilation tag must be set to 0 if the album track is from a regular release (Single, EP, LP), must be set to 1 if the release contains various artists, set to 2 if the track is a live and finally set to 3 if release is a mix.

The album art file (*1000x1000*) must be embedded in all audio file as the *Front cover*. Some other tags can be filled, such as BPM, Key, Lyrics, Comment, Genre, Style, Producer etc, but they need to be manually fetched from the internet.

## Extended tags

ManaZeak also support tags that are not mandatory to properly run, but do add some cool flavor to tracks, albums and artists pages. Here is the list of extended tags :

| Vorbis | ID3 | Description | Syntax |
| ------ | --- | ----------- | ------ |
| `ARRANGER` | `TIPL` | `%arranger%` | The artist that made the track arragements\* |
| `CATALOGNUMBER` | `TXXX`\** | `%catalog%` | The release catalog number in label's catalog |
| `EAN/UPN` | `TXXX`\** | `%upcean%` | The release unique barcode |
| `ENGINEER` | `TXXX`\** | `%engineer%` | The mixing and mastering engineer that worked on track\* |
| `ISRC` | `TSRC` | `%isrc%` | The track unique ISRC code |
| `LYRICIST` | `TEXT` | `%author%` | The track lyrics writers\* |
| `LYRICS` | `USLT` | `%lyrics%` | The track lyrics |
| `MOOD` | `TMOO` | `%mood` | The track moodbar as an array of length 3000 |
| `BPM` | `TBPM` | `%bpm` | The track bpm\* |
| `INITIALKEY` | `TKEY` | `%key` | The track tonal key\* |
| `LOCATION` | `TXXX`\** | `%location` | The list of studios where the track where recorded\* |
| `RECORDINGDATE` | `TXXX`\** | `%recorddate` | The date range for track recording\*** |

\* If more than one value, separate them alphabetically ordered, semicolon separated ('**;** ')

\** Partly supported tags for ID3, needs to be written in user frame.

\*** Format dates as YYYY-MM-DD/YYY-MM-DD with first date being the record begining and last date being the ending date

---

# Full example

Let's admit the following, exagerated, *MyLib* library as example:

```
+ MyLib
|--+ AC-DC
│  │--+ 2018-04-16 - New Remix - Single
|  |  |--+ AC-DC - 2018 - New Remix - Single - 101 - Metallica, Yes - Through The Never (feat. Daniels, Jack) (AC-DC Remix).flac
|  |  |--+ AC-DC - 2018 - New Remix - Single - Front.jpg
```

In this configuration, **AC-DC** is the release artist, the album was released in **2018**, under the name **New Remix - Single**. The only track is part of the disc **1**, with the track number **01**. **Metallica** and **Yes** are the track original artists. The track title is **Through The Never (feat. Jack, Daniels) (AC-DC Remix)**. The track is featuring **Daniels** and **Jack** artists and the remixer name is **AC-DC**. The composer tag, the producer tag, the label tag, the genre tag, the language tag, the release date tag and the compilation tag must be retrieved from the internet (or from your knowledge). Here are the suggested tags for this example track:

| ID3 tag | Value |
| -------:| ----- |
| **Title** | Through The Never (feat. Jack, Daniels) (AC-DC Remix) |
| **Artist** | AC-DC |
| **Year** | 2018 |
| **Album** | New Remix - Single |
| **Album artists** | AC-DC |
| **Genres** | Dubstep; Hard Rock |
| **Disc number** | 1 |
| **Disc total** | 1 |
| **Track number** | 1 |
| **Track total** | 1 |
| **Performer** | AC-DC; Daniels; Jack|
| **Composer** | Metallica (James); Yes (Andy, Ian) |
| **Producer** | Bob Erzin |
| **Label** | Messe Basse Production Records |
| **Language** | AUS |
| **Release date** | 2018-04-16 |
| **Compilation** | 0 |
| **Cover** | AC-DC - 2018 - New Remix - Single - Front.jpg |
| **Arranger** | Jack Daniels |
| **Catalog** | MBPLP198 |
| **EAN/UPN** | 0913213252806 |
| **Engineer** | Bob Rock |
| **ISRC** | FR9600000000 |
| **Author** | Jim Morrisson |
| **Lyrics** | Bla bla bla, I'm a singer... |
| **Mood** | [255,0,0,255,255,255...] |
| **BPM** | 190; 130; 190 |
| **Key** | C min; A Maj |
| **Location** | Studio Gwak (Hollywood, USA) |
| **Recording Date** | 1992-04-16/2021-10-01 |

# Classical pieces

In addition to all the previously explained tags, classical pieces requires some more tags, to properly store all useful information. Those tags may not be available in mp3 files.

The `OPUS` tag must contain the piece opus, according to the composer's catalog. It's this strange number (that starts with *BWV* for Bach, *RV* for Vivaldi etc). It allow ManaZeak to sort a composer's catalog, regardless the orchestra that plays it.

An optionnal `SUBTITLE` may be provided, to store any additionnal information about the track movement (**Il quattro staggioni**, **Mass in C Dur** etc.). It was mainly made to avoid filename of more than 255 characters.
