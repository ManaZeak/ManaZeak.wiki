Proper naming and tagging is a lot, but is not enough for a full ManaZeak experience! To achieve this, the ManaZeak backend require informations related to the artists, genres and labels of your audio library. External assets are not mandatory and ManaZeak will still work well without them, but it will use a lot of default pictures in the user interface, which can be unattractive on large libraries.

An easy way to drastically enhance the experience is for you to provide, for each of the following subject, a picture and a `JSON` describing the item. In a specific folder, let's call it `assets/`, you may create the following tree structure ;

Once you're reading of this articles is done, you may have a look on the [MzkLibraryAssets](https://github.com/ManaZeak/MzkLibraryAssets) repository, as it provides the basic structure of this `assets/` folder, and a pre-filled `GenresTaxonomy.json` file. You can clone it on your local machine and use it as a starting point to fill it according to your audio library.

```
+ assets
|--+ artists
|--|--+ img
|--|--+ txt
|--+ genres
|--|--+ img
|--|--+ txt
|--+ labels
|--|--+ img
|--|--+ txt
```

This `assets/` folder will be the one used and referenced as `RESOURCES_PATH` in the ManaZeak's installation process. You need to match the structure described in this article for ManaZeak to properly recognized and linked those assets to the audio library data.

## Artists guidelines

Following those guidelines will allow any user on your instance, to benefit a detailled view for artists, with a profile pictures and related information about them. For administrators, it represents a lot of work, because you'll have to fetch both image and textual information by yourself (no API used mean total sovereignty over your data), but the result is very sweet! Beware that by artists, we mean either an album artist, a composer, a producer and a performer. Artists can also be single person, or a band composed of several people.

In the `artists/img/`, you can store an image for each artists of your audio library. The picture must be named exactly as the artists are. For special characters, forbidden in some OS, replace them with a hyphen.

In the `artists/txt/` sub-folder, you can create a `JSON` file for each artists, that can contain several useful information about them. This `JSON` must  be also named exactly as the artists are, and forbidden characters must be replaced with a hyphen. The `JSON` must match the following syntax:

```json
{
    "name": "Teminite",
    "yearsActive": "2013-XXXX",
    "originCountry": "GBR",
    "bio": "The artist biography",
    "links": [{
        "type": "facebook",
        "url": "https://www.facebook.com/Teminite/"
    }, {
        "type": "soundcloud",
        "url": "https://soundcloud.com/teminite/"
    }, {
        "type": "beatport",
        "url": "https://www.beatport.com/artist/teminite/332510/"
    }, {
        "type": "discogs",
        "url": "https://www.discogs.com/fr/artist/3316622-Teminite/"
    }],
    "members": [{
        "name": "Sam Norris",
        "birth": "1997-08-31",
        "death": "",
        "placeOfBirth": "Branstaple",
        "countryOfBirth": "GBR",
        "yearsActive": "2013-XXXX",        
        "bio": "The member biography"
    }],
  "testimony": {
    "from": "the tesimony author",
    "text": "Some words the author used to describe or talk about the artist"
  }
}
```

Check the end of this article for a full basic example.

## Genres guidelines

In the `genres/img/` sub-folder, you can store images that illustrates the genre. It gives a true, old school, iTunes look to the genre view! The image must be named exactly as the genres are, and you must replace forbidden characters with a hyphen.

In the `genres/txt/` sub-folder, you can store textual information about the genre. It is mainly a description of it, because several information are stored in the following point. The syntax is pretty straightforward:

```json
{
    "description": "The genre description"
}
```

In the `genres/` folder, you also can create a `GenresTaxonomy.json` file. This file is some kind of musical genre taxonomy and requires a lot of research. You can of course create your own, but you can also use the one proposed in the [MzkLibraryAssets](https://github.com/ManaZeak/MzkLibraryAssets) repository. It must follow this specific syntax: 

```json
{
    "genres": [{
        "name": "Ambient",
        "info": {
          "alias": [],
          "start": "1969",
          "place": ["GBR", "JAM", "JPN"],
          "influences": [
            "Electronic",
            "Minimal",
            "Dub",
            "Experimental"
          ]
        },
        "subgenres": [{
            "name": "Chill-Out",
            "info": {
              "alias": ["Chill", "Chill Out", "Chillout"],
              "start": "1989",
              "place": ["GBR"],
              "influences": [
                "Ambient",
                "Electronic",
                "New Age"
              ]
            },
            "subgenres": []
         }]
    }]
}
```

Check the end of this article for a full basic example.

## Labels guidelines

In the `labels/img/` sub-folder, you can store labels' logo. You must ensure they are named exactly as the labels are, and replace all forbidden characters with a hyphen.

In the `labels/txt/` sub-folder, you can store the labels' textual information in a `JSON` file. You'll have to fetch those information from the internet. You must match the following syntax:

```json
{
    "name": "Elektra Records",
    "yearsActive": "1950-XXXX",
    "originCountry": "USA",
    "mainArtists": ["Metallica", "Mötley Crûe", "Queen", "The Doors"]
}
```

## Basic example

Let's take the following audio library as an example. We admit the label is Elektra Records, and all files are tagged with the genre Thrash Metal. For simplification, artist, composer, producer and performer are all set to Metallica.

```
|--+ Metallica
|--|--+ 1982 - Kill'Em All
```

With this given library, the `assets/` folder would have the following structure and files:

```
+ assets
|--+ artists
|--|--+ img
|--|--|--+ Metallica.jpg
|--|--+ txt
|--|--|--+ Metallica.json
|--+ genres
|--|--+ GenresTaxonomy.json
|--|--+ img
|--|--|--+ Thrash Metal.jpg
|--|--+ txt
|--|--|--+ Thrash Metal.json
|--+ labels
|--|--+ img
|--|--|--+ Elektra Records.jpg
|--|--+ txt
|--|--|--+ Elektra Records.json
```