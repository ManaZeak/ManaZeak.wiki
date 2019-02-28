### Folder structure

The folder structure is a central element that must be properly applied to embrasse the full capabilities of ManaZeak. Indeed, some database information are directly taken from this structure, this is why a maximum attention is required when building library.

- The ManaZeakArtists (*MzkA*) directory must be composed of sub-directories named after the release artists name (litteraly the artists that released the album). The release artist name case must be respected and all forbidden chars must be replaced with a spaced hyphen (i.e. ' **-** '). Guiding and trailing dots must be removed.

- Each artist folder must be filled with sub-directories that are named after the artist's albums. Albums name must be title case (each word begin with a capital letter) and forbidden chars must be replaced with a spaced hyphen (i.e. ' **-** '). Trailing dots must be removed. Those albums must be named with the following pattern: **%year% - %album title%**

- If an album contains from one to three track, the mention ' **- Single**' must appear at the end of the album name.

- If the album contains from 3 to 6 tracks, the mention ' **EP**' must appear at the end of the album name.

Let's take an example we will fill through the **MzkA** convention. Here you can see a basic example with one artist and one album in it.

```
+ MzkA
|--+ AC-DC
│  │--+ 1975 - T.N.T. - Single
```

### File structure

Now that the library's skeleton is built, one has to fill it with files. Those can be both audio files (**.mp3** or **.flac**) or images (**.jpg** or **.png**).

- All artists folder must contain a *500x500* artist image (preferably **.jpg**, since they are embedded in tracks), named exactly after the artist folder, with the same naming restrictions, except for trailing dots.

- All albums folder might contain a *1000x1000* album art (preferably **.jpg**, since they are embedded in tracks), named using the following pattern: **%release artist% - %year% - %album title% - Front**

- All albums folder must contain supported audio files (**.mp3** and **.flac**), named using the following pattern: **%release artist% - %year% - %album title% - %disc number%%track number% - %artist% - %title%**

*NB:*
- The **%release artist%** must be the same as the artist folder name
- If the title contains a featured artist/remix artist, the **%featuring%** or **%remixer%** must be retrieved from the **%title%**
- Quotes or double quotes are strictly forbidden in title (must be replaced with `-`), so are parenthesis*
- If **%release artist%**, **%artist%**, **%featuring%** or **%remixer%** is composed of more than one name, they must be alphabetically ordered and colon separated (**,** ).

*If you are a regex master, mp to clear this parenthesis restriction..

```
+ MzkA
|--+ AC-DC
│  │--+ 1975 - T.N.T. - Single
|  |  |--+ AC-DC - 1975 - T.N.T. - Single - 101 - AC-DC - T.N.T..flac
|  |  |--+ AC-DC - 1975 - T.N.T. - Single.jpg
|  |--+ AC-DC.jpg
```

### File tagging

Images metadata do not require a specific tagging process. Audio file in the contrary must be properly filled with miscelaneous metadata to ensure the best experience in ManaZeak.
Before filling the tags, here is a description of each ID3 field, and how to compose them:

| ID3 tag | Description | Syntaxe |
| -------:| ----------- | ------- |
| **Title** | The track title, including feat and remix if any | **%title%** (feat. **%featuring%**\*) (**%remixer%**\* Remix)|
| **Artist** | The artist that perform the track. The remixer artists if any | **%artist%**\* or **%remixer%**\* |
| **Year** | The track release year | **%year%** |
| **Album** | The track album title | **%album%** |
| **Disc number** | The track disc number | **%disc number%** |
| **Disc total** | The total disc count in the album | **%disc total%** |
| **Track number** | The track number relative to the disc number | **%track number%** |
| **Track total** | The total track number relative to the disc number | **%track total%** |
| **Performer** | It contains both the track artist and the featuring artist if any | **%artist%**\* and **%featuring%**\* concatenation
| **Composer** | It contains the track artist, with the artist real name in parenthesis if any | **%artist%** (**%artist real name%**\*\*) \* |
| **Album artists** | Concatenation of track **%artist%** tag for every album track | **%album artists%**\* |

\* If more than one artist, separate them alphabetically ordered, semi colon separated ('**;** ')

\*\* If more than one real name, separate them alphabetically ordered, colon separated ('**,** ')

The album art file (*1000x1000*) must be embedded in all audio file as the *Front cover*. Some other tags can be filled, such as BPM, Key, Lyrics, Comment, Genre, Style, Producer etc, but they need to be manually fetched from the internet.

### Full example

Let's admit the following, exagerated, *MzakA* library as example:

```
+ MzkA
|--+ AC-DC
│  │--+ 2018 - New Remix - Single
|  |  |--+ AC-DC - 2018 - New Remix - Single - 101 - Metallica, Yes - Through The Never (feat. Jack, Daniels) (AC-DC Remix).flac
|  |  |--+ AC-DC - 2018 - New Remix - Single.jpg
|  |--+ AC-DC.jpg
```

In this configuration, **AC-DC** is the release artist, the album was released in **2018**, under the name **New Remix - Single**. The only track is part of the disc **1**, with the track number **01**. **Metallica** and **Yes** are the track original artists. The track title is **Through The Never (feat. Jack, Daniels) (AC-DC Remix)**. The track is featuring **Jack** and **Daniels** artists and the remixer name is **AC-DC**. Here are the suggested tags for this example track:

| ID3 tag | Value |
| -------:| ----- |
| **Title** | Through The Never (feat. Jack, Daniels) (AC-DC Remix) |
| **Artist** | AC-DC |
| **Year** | 2018 |
| **Album** | New Remix - Single |
| **Disc number** | 1 |
| **Disc total** | 1 |
| **Track number** | 1 |
| **Track total** | 1 |
| **Performer** | AC-DC; Daniels; Jack|
| **Composer** | Metallica (James); Yes (Andy, Ian) |
| **Album artists** | AC-DC |
