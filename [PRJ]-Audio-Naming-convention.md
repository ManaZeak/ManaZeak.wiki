ARTICLE REFACTORING IN PROGRESS...


This article aims to explain how to properly organize your files, and how to tag them so you get the most out of *ManaZeak*. Here is the table of contents :

- [Folder structure](#folder-structure)
- [File structure](#file-structure)
- [File tagging](#file-tagging)

Those points describes the baseline tagging convention for both modern and ancient compositions.

# Folder structure

The folder structure is a central element that must be properly applied to embrace the full capabilities of *[ManaZeak](https://github.com/ManaZeak/ManaZeak)*. This is because some database information are directly inferred from this structure, which is why building the library requires extreme care. Here are the common guidelines :

The main directory (the one that will hold all the audio files) must be composed of sub-directories named after the release artists name (literally the artists that released the albums). The release artist name case must be respected and all forbidden characters (from all OSs) must be replaced with a hyphen (*i.e.* '**-**'). Preceding and trailing dots must be removed for the release artist folder.

Each artist folder must be filled with sub-directories that are named after the artist's albums. Album names must be title case (each word begins with a capital letter) and forbidden characters (from all OSs) must be replaced with an hyphen (*i.e.* '**-**'). If the album title contains trailing dots, they must be removed. Those albums must be named with the pattern :

`%release date% - %album title%`

The `%release date%` must be formatted as YYYY-MM-DD ;

If an album contains between one to three tracks, the mention ` - Single` might\* appear at the end of the album name ;

If the album contains between 3 to 6 tracks, the mention ` EP` might\* appear at the end of the album name.

\*It must be suffixed only if the artist hasn't specified the release type. Otherwise, consider the original release type and ignore the suffix addition.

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

All albums folders may contain a *1000x1000* album art (preferably *.jpg*, since they are lighter and because they are embedded in tracks), named using the following pattern :

`%release artist% - %year% - %album title% - Front`

All album folders must contain supported audio files (*.mp3* or *.flac*), named using the following pattern :

`%release artist% - %year% - %album title% - %disc number%%track number% - %artist% - %title%`.

The `%release artist%` must be the same as the artist folder name.

If the title contains a featured artist/remix artist, the `%featuring%` or `%remixer%` must be retrieved from the `%title%`.

Quotes or double quotes are strictly forbidden in title (must be replaced with '-'), so are nested parenthesis. If you are a regex master, mp the team to clear this parenthesis restriction.

If the `%release artist%`, the `%artist%`, the `%featuring%` or the `%remixer%` is composed of more than one name, they must be alphabetically ordered and comma separated.

Here is an example of properly named files, following this naming convention (this fictional case covers all the convention) :

```
+ MyLib
|--+ AC-DC
│  │--+ 1975-04-16 - T.N.T. - Single
|  |  |--+ AC-DC - 1975 - T.N.T. - Single - 101 - AC-DC, Metallica - T.N.T. (feat. M, Nuno Bettencourt) (2Pac, Tao H Remix).flac
|  |  |--+ AC-DC - 1975 - T.N.T. - Single - 102 - AC-DC, Iron Maiden - Highway To Swag.mp3
|  |  |--+ AC-DC - 1975 - T.N.T. - Single - Front.jpg
...
```

# File tagging

To ensure *ManaZeak* make the perfect link between tracks, albums and artists, audio file must filled with miscellaneous metadata to ensure the best experience in *[ManaZeak](https://github.com/ManaZeak/ManaZeak)*. Images in the contrary does not require a specific tagging process. Since both *.mp3* or *.flac* format are supported, the following tags will be describe for both [ID3](https://en.wikipedia.org/wiki/ID3) frames and [Vorbis](https://en.wikipedia.org/wiki/Vorbis) frames.

## Mandatory tags

All examples presented in each of these subsections doesn't reflect any true. They are only presented to show the most complex cases of each tag.

#### Track title

Vorbis: `TITLE` / ID3: `TIT2` / Wiki notation `%title%`

The track title must hold several information about the track. There are three different use cases, that can be mixed. The easiest one is if the track doesn't have any featured artist nor remixer. In that case, Simply write the track title, using a capital letter at the beginning of each word. For the track `AC-DC - 1975 - T.N.T. - Single - 101 - Caravan - In The Land Of Grey And Pink.flac`, the `%title%` tag will be **In The Land Of Grey And Pink**.

If the track features an invited artist, the title must be suffixed with the mention `(feat. %featuring artist%)`. In case there are several featuring artists, they must be alphabetically sorted and separated with a comma followed with a space. For the track `AC-DC - 1975 - T.N.T. - Single - 101 - AC-DC, Metallica - T.N.T. (feat. M, Nuno Bettencourt).flac`, the `%title%` tag will be **T.N.T. (feat. M, Nuno Bettencourt)**.

Also, if the track has been remixed, the title must be suffixed with the mention `(%remix artist% Remix)`. As for featuring artists, if there are several artists that remixed the track, they must be alphabetically sorted and separated with a comma followed with a space. For the track `AC-DC - 1975 - T.N.T. - Single - 101 - AC-DC, Metallica - T.N.T. (2Pac, Tao H Remix).flac`, the `%title%` tag will be **T.N.T. (2Pac, Tao H Remix)**.

Finally, if the track is both featuring an artist and is remixed, the `(feat. %featuring artist%)` mention must be place before the `(%remix artist% Remix)` mention. For multiple artists in each of these mentions, they must be alphabetically sorted and separated with a comma followed with a space. For the track `AC-DC - 1975 - T.N.T. - Single - 101 - AC-DC, Metallica - T.N.T. (feat. M, Nuno Bettencourt) (2Pac, Tao H Remix).flac`, the `%title%` tag will be **T.N.T. (feat. M, Nuno Bettencourt) (2Pac, Tao H Remix)**.

#### Track artist

Vorbis: `ARTIST` / ID3: `TPE1` / Wiki notation `%artist%`

The track artist is literally the artist that plays the track. It does not take into account any featuring artist (see Track performer). There are two different use cases, that can't be mixed. If the track isn't remixed, then the artist name simply is the one present one the file name, after the track number. If there are several artists, they must be alphabetically sorted and separated with a semi-colon followed with a space. For the track `AC-DC - 1975 - T.N.T. - Single - 101 - AC-DC, Metallica - T.N.T..flac`, the `%artist%` tag will be **AC/DC; Metallica**.

In case the track is remixed, then the `%artist%` tag must be only filled with the remixer name. If there are several artists that remixed the track, they must be alphabetically sorted and separated with a semi-colon followed with a space. For the track `AC-DC - 1975 - T.N.T. - Single - 101 - AC-DC - T.N.T. (Metallica, Yes Remix).flac`, the `%artist%` tag will be **Metallica; Yes**.

#### Track date

Vorbis: `DATE` / ID3: `TDRC` / Wiki notation `%year%`

The track date is only composed of the track's year of release. This value can't be set under 1900, and must be four digit long. There are no upper bound (to allow pre-release to be dropped on *ManaZeak*), but be sure to set a realistic value, avoid year 9999! For the track `AC-DC - 1975 - T.N.T. - Single - 101 - AC-DC - T.N.T..flac`, the `%year%` tag will be **1975**.

#### Track album

Vorbis: `ALBUM` / ID3: `TALB` / Wiki notation `%album%`

The track album title is pretty straightforward. Like it is explained in the [Folder Structure](#folder-structure) section, it must be composed of the album title, and if the release is a single or an EP, it must be suffixed with either ` - Single` or `EP`. For the track `AC-DC - 1975 - T.N.T. - Single - 101 - AC-DC - T.N.T..flac`, the `%album%` tag will be **T.N.T. - Single**.

#### Track disc number/total disc

Vorbis: `DISCNUMBER` / ID3: `TPOS` / Wiki notation `%disc number%`

Vorbis: `DISCTOTAL` / ID3: `TPOS` / Wiki notation `%total disc%`

The disc number tag contains the track's disc position, starting from 1 (obvious, isn't it). If an album have several discs, then the track's disc number must be increment accordingly. For the track `AC-DC - 1975 - T.N.T. - Single - 301 - AC-DC - T.N.T..flac`, the `%disc number%` tag will be **3**.

The disc total is the total amount of disc of the release (again, that's obvious). This information can't be found on the track filename, but can be easily found looking at the whole album folder. For the track `AC-DC - 1975 - T.N.T. - Single - 301 - AC-DC - T.N.T..flac`, we assume that the third disc is the last one of the release, the `%total disc%` tag will be **3**.

Those two tags are handled differently, depending on the file type. For *.flac* files, they are separated tags as previously recommended. But for *.mp3* files, the `%total disc%` tag doesn't exist. In order to still keep this information, the `%total disc%` tag value must be concatenated in the `%disc number%` tag. To do so, suffix the `%disc number%` tag with **/%total disc%**. For the track `AC-DC - 1975 - T.N.T. - Single - 201 - AC-DC - T.N.T..flac`, we assume that the release is composed of three discs, the `%disc number%` tag will be **2/3** (for a *.mp3* file only).

#### Track number/total track

Vorbis: `TRACKNUMBER` / ID3: `TRCK` / Wiki notation `%track number%`

Vorbis: `TRACKTOTAL` / ID3: `TRCK` / Wiki notation `%total track%`

The track number must contain the track position relatively to the disc it is held on. For the track `AC-DC - 1975 - T.N.T. - Single - 202 - AC-DC - T.N.T..flac`, the `%track number%` tag will be **2**.

The total track must contain the amount of tracks the release is composed of, regardless the disc number. This information can't be found on the track filename, but can be easily found looking at the whole album folder. For the track `AC-DC - 1975 - T.N.T. - Single - 202 - AC-DC - T.N.T..flac`, we assume that the release is composed of two discs of ten tracks, the `%total track%` tag will be **20**.

Those two tags are handled differently, depending on the file type. For *.flac* files, they are separated tags as previously recommended. But for *.mp3* files, the `%total track%` tag doesn't exist. In order to still keep this information, the `%total track%` tag value must be concatenated in the `%track number%` tag. To do so, suffix the `%track number%` tag with **/%total track%**. For the track `AC-DC - 1975 - T.N.T. - Single - 201 - AC-DC - T.N.T..flac`, we assume that the release is composed of two discs of ten tracks, the `%track number%` tag will be **1/20** (for a *.mp3* file only).

#### Track performer

Vorbis: `PERFORMER` / ID3: `TOPE` / Wiki notation `%performer%`

The track performer is a concatenation of the track `%artist%` and the `%featuring%` artist if any. If the track has no featuring artist, then the `%performer%` tag will be identical to the `%artist%` tag. If there are several artists, they must be alphabetically sorted and separated with a semi-colon followed with a space. For the track `AC-DC - 1975 - T.N.T. - Single - 201 - AC-DC - T.N.T..flac`, the `%performer%` tag will be **AC/DC**.

Otherwise, if the track is featuring one or several featuring artists, they must be concatenated with the track artists. If there are several artists or/and featuring artists, they must be alphabetically sorted and separated with a semi-colon followed with a space. For the track `AC-DC - 1975 - T.N.T. - Single - 201 - AC-DC, Metallica - T.N.T. (feat. Babylon).flac`, the `%performer%` tag will be **AC/DC; Babylon; Metallica**.

#### Track composer

Vorbis: `COMPOSER` / ID3: `TCOM` / Wiki notation `%composer%`

The track composer is field that has a specific format. It must contain the list of artists that composed the original track (even if it is remixed, the remixer name should not be written by default in the composer field, but only if the remixer do composed the original track). If there are several composers, they must be alphabetically sorted and separated with a semi-colon followed with a space.

Because artists often have scene names that differs from their real name, this information must be included when possible. We take here for a fictional artist, *ZEAZ* being his scene name, *Jean Bal* being his real name. This artist would appear in the `%composer%` field as **ZEAZ (Jean Bal)**.

This information can't be found on the track filename, it has to be found from the internet or from your musical knowledge. For the track `AC-DC - 1975 - T.N.T. - Single - 201 - AC-DC - T.N.T..flac`, the `%composer%` tag will be **Jimi Hendrix (Johnny Allen Hendrix); Lexxi Foxxx (Travis Haley)**.

#### Track album artist

Vorbis: `ALBUMARTIST` / ID3: `TPE2` / Wiki notation `%album artist%`

The track album artist field must be filled with the artist that released the album only. This field isn't intended to contain multiple values, so for a release made by several artists, you have to choose one of them and forget about the other one(s). For the track `AC-DC - 1975 - T.N.T. - Single - 101 - Metallica - T.N.T..flac`, the `%album artist%` tag will be **AC/DC**.

#### Track album producer

Vorbis: `PRODUCER` / ID3: `TPUB` / Wiki notation `%producer%`

The track producer is the one responsible for the artist management, and track production. It is not necessarily the recording, mixing or mastering engineer. If there are several producers, they must be alphabetically sorted and separated with a semi-colon followed with a space.

This information can't be found on the track filename, it has to be found from the internet or from your musical knowledge. For the track `AC-DC - 1975 - T.N.T. - Single - 101 - Metallica - T.N.T..flac`, the `%album artist%` tag will be **Bob Rock; Johnny Cash**.

#### Track genre

Vorbis: `GENRE` / ID3: `TCON` / Wiki notation `%genre%`

The track genre must contain a genre that is referenced in the [supported genres and styles](https://github.com/ManaZeak/ManaZeak/wiki/%5BADM%5D-Supported-genres-and-styles). *ManaZeak* makes no distinction between genres and styles. If there are several genres, they must be alphabetically sorted and separated with a semi-colon followed with a space. This information can't be found on the track filename, it has to be found from the internet or from your listening/classification abilities. For the track `AC-DC - 1975 - T.N.T. - Single - 101 - AC-DC - T.N.T..flac`, the `%performer%` tag will be **Hard Rock; Rock**.

#### Track label

Vorbis: `LABEL` / ID3: `TCOP` / Wiki notation `%label%`

The track label is the initial copyright holder. It is not meant to hold several values : only the first label must be used (except for remasters, re-issues etc.).

If the label name doesn't contain the word *Records*, it must be suffixed with it (to let *ManaZeak* know it is a label and not an artist). For example, the **Messe Basse Production** label must be written **Messe Basse Production Records** in the `%label%` tag.

In case of an auto-production, the `%label%` tag must be filled with the `%album artist%` tag value, with the **Records** suffix.

This information can't be found on the track filename, it has to be found from the internet or from your musical knowledge. For the track `AC-DC - 1975 - T.N.T. - Single - 101 - AC-DC - T.N.T..flac`, the `%label%` tag will be **Atlantic Records**.

#### Track country

Vorbis: `LANGUAGE` / ID3: `TLAN` / Wiki notation `%country%`

The track language doesn't defines the lyrics language, but the original country of the `%album artist%`. The language tag value must be a trigram made of three capital letters, that are in the [list of NATO country codes](https://en.wikipedia.org/wiki/List_of_NATO_country_codes). If the album artist comes from several countries, they must be alphabetically sorted and separated with a semi-colon followed with a space.

This information can't be found on the track filename, it has to be found from the internet or from your musical knowledge. For the track `AC-DC - 1975 - T.N.T. - Single - 101 - AC-DC - T.N.T..flac`, the `%country%` tag will be **AUS**.

#### Track type (compilation tag)

Vorbis: `COMPILATION` / ID3: `TCMP` / Wiki notation `%compilation%`

The track type is defined in the `%compilation%` tag. There are four different release types ; **0** is for all official releases, **1** are for compilation (greatest hits, various artists), **2** is for all live releases and **3** is for all release that are a DJ mix. The `%compilation%` tag must be a single digit strictly in between **0** and **3**.

This information can't be found on the track filename, it has to be found from the internet or from your musical knowledge. For the track `AC-DC - 1975 - T.N.T. - Single - 101 - AC-DC - T.N.T..flac`, we assume it is a official release, the `%compilation%` tag will be **0**.

#### Track release date

Vorbis: `RELEASEDATE` / ID3: `TDOR` / Wiki notation `%release date%`

The track release date is the day the track was released. It must be formatted as YYYY-MM-DD. If the release day can't be found, the default month is january (01) and the day 01 as well.

This information can be found on the album filename. For the track `AC-DC - 1975 - T.N.T. - Single - 101 - AC-DC - T.N.T..flac`, the `%release date%` tag will be **1975-04-16**.

#### Track cover

Vorbis: `COVER` / ID3: `APIC` / Wiki notation `%cover%`

The track cover is the *.jpg* or *.png* file that must exists next to the album tracks. It must be embeded in the tags as the *Front Cover* image. For the track `AC-DC - 1975 - T.N.T. - Single - 101 - AC-DC - T.N.T..flac`, the `%release date%` tag will be **AC-DC - 1975 - T.N.T. - Single - Front**.

| Vorbis | ID3 | Wiki notation | Syntax |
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

## Additionnal tags

## Extended tags

*ManaZeak* also support tags that are not mandatory to properly run, but do add some cool flavor to tracks, albums and artists pages. Here is the list of extended tags :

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

The `OPUS` tag must contain the piece opus, according to the composer's catalog. It's this strange number (that starts with *BWV* for Bach, *RV* for Vivaldi etc). It allow *ManaZeak* to sort a composer's catalog, regardless the orchestra that plays it.

An optionnal `SUBTITLE` may be provided, to store any additionnal information about the track movement (**Il quattro staggioni**, **Mass in C Dur** etc.). It was mainly made to avoid filename of more than 255 characters.



Here is the old wiki article version
---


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
