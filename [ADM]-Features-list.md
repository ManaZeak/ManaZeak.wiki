ManaZeak aims to offer several ways to browse and explore an audio library, in a restrained community of chosen people. Here is an overview of what ManaZeak proposes to its users.

## Audio library and assets

ManaZeak is based on a given collection of audio files, that met the standard explained in the [audio naming convention](https://github.com/ManaZeak/ManaZeak/wiki/%5BPRJ%5D-Audio-Naming-convention). This way, track information are inserted and linked in database to provide the best experience for the end user. Along those audio files, administrators can provide an assets folder, that will contain artists, labels and genres pictures, and artists biographies to enhance the user interface. The structure of this folder is described in the [external assets](https://github.com/ManaZeak/ManaZeak/wiki/%5BPRJ%5D-External-assets) wiki entry.

Both the audio library and the library assets can be automatically synced between the ManaZeak server and several machines, using the SyncThing software. This real time syncing allow the library edition straight from the web interface, that will be automatically retrieved on linked devices. Allowing users to add artists description, bio and links, or to update the tracks metadata on the fly.

## Users

ManaZeak is meant to be private, this is why it provides a user system that only allow new users if they explicitly provide an invitation code, that they obtained from an already registered user. Additionnaly, the user structure is hierrachical, from a super user, to leaf users, who can't invite people. The depth is by default set to allow friends of friends to register. 

When you register a user, you have a godfather (the one that sent you an invitation link). You can have godchilds (people whom you sent your invitation code to) only if you're not to deep in the user hierrarchy. At any time, administrator users can deactivate or delete an account. Deleting an account will re-attach all its godchild to its godfather.

Users can be decorated with badges, determined by administrator users. Users can also submit wishes to the administrator users, so they can explain something that could be missing from the library, or suggest artists. Finally, users can be granted permissions, in order to edit tags, or any other kind of [permissions](https://github.com/ManaZeak/ManaZeak/wiki/%5BDEV%5D-User-Permissions).

## Basic player

ManaZeak features "must-have" features, such as play, pause, stop, volume, playback speed, previous and next. Note that previous and next are relative to the album currently playing, or if no album is playing, to the current view the user have. It will select a random album that matches the genre of one that was listened if previous/next overflows the album bounds (first or last track). 

It also features a queuing system, with an order that can be changed at any time, to override this previous/next behavior. Finally, several repetition modes (none, one, album) or shuffling modes (none, shuffle, random) are available; both will override the previous/next behavior when appropriated.

The track progress bar is based on a [moodbar](https://ismir2005.ismir.net/proceedings/1023.pdf) implementation, to offer a unique way to visualize the different sections of the track. The moodbar perform an audio analysis of the listened track, samples it and gives for each of them a color according to the low, mid and high frequency intensity of the sample.

## Playlists

Users can create playlist, with a visibility status. Some can be private to the user, while other can be public. The public playlists from all users are visible in a community page. Public playlists can have a contribution setting, allowing or not other users to add track to it. Playlist tracks can be ordered in any way.

Users can define and pin their preffered playlist to the user interface so they are easily opened. Those playlist can either be owned by the user, or be public playlists from other users.

## Advanced player

ManaZeak also propose a playback mode that will automatically suggests tracks to the user, that matches its listening habbits. Based on similarities between musical genres/styles and on the genre taxonomy (link between genres/styles). ManaZeak collects statistics about the user (don't worry, not the Google collection style) to better build the user listening profile.

Users also have access to their listening history and statistics, in a dashboard that summarize all these information in a nice and smooth way.

## Views

To properly display the huge amount of information stored in tracks, and the link between all of them, ManaZeak offers several views. Those views gives details about a given artist (performer, producer, composer), album, country, label, date (precise or bounded between two dates) or genre. Those views are the core one, and are completed with specific views ; a party view (for background usage), a 3D world map view, or custom views with audio analyzer and visualizations.

For all the rest (views that are not displaying tracks or so), the user will have access to a community page to browse existing public playlists, to its profile page to updat its information or to a help center.