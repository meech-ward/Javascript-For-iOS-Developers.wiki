## Exercise

> Note: If you get stuck and need help, here's a half completed version of this assignment: <https://github.com/meech-ward/Javascript-For-iOS-Developers/wiki/Half-Completed-Albums>

You are going to implement a program that manages music playlists using objects and arrays.

The program will consist of:
  1. An object, the `library`, that will store all the information about tracks and playlists.
  2. A collection of functions that will perform certain operations on the `library`, for example `printPlaylists`.

The `library` object is structured like this:

```javascript
const library = {
  tracks: { 123: { id: 123,
                   name: "Code Monkey",
                   artist: "Jonathan Coulton",
                   album: "Thing a Week Three" },
            456: { id: 456,
                   name: "Model View Controller",
                   artist: "James Dempsey",
                   album: "WWDC 2003"}
          },

  playlists: { 789: { id: 789,
                      name: "Coding Music",
                      tracks: [123, 456]
                    }
             }
};
```

You will need to implement the following functions:

  - `printPlaylists`
  - `printTracks`
  - `printPlaylist`
  - `addTrackToPlaylist`
  - `addTrack`

Tips:

  - Get one function working before moving onto the next.
  - Call the function to make sure it's working.
  - Feel free to create extra functions.

## Steps

1. Create a new javascript file and copy the library object into the top of the file.

2. Add a `printPlaylists` function that prints out the following:

```js
p01: Coding Music - 2 tracks
p02: Other Playlist - 1 tracks
```

Remember to call the function to make sure that it's working. You could do it like this:

```js
function printPlaylists() {
  // Logic that prints out the playlists
}

printPlaylists();
```

> Note: you could use a [for...in](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...in) loop here.


3. Add a `printTracks` function that prints out the following:

```js
t01: Code Monkey by Jonathan Coulton (Thing a Week Three)
t02: Model View Controller by James Dempsey (WWDC 2003)
t03: Four Thirty-Three by John Cage (Woodstock 1952)
```

4. Add a `printPlaylist` function that accepts a `playlistId` and prints a list of tracks for a given playlist. Example:


```js
function printPlaylist(playlistId) {
	// Logic
}
printPlaylist("p01");
```

Would print out:

```bash
t01: Code Monkey by Jonathan Coulton (Thing a Week Three)
t02: Model View Controller by James Dempsey (WWDC 2003)
```

5. Add a `addTrackToPlaylist` function to add an existing track to an existing playlist.

```js
function addTrackToPlaylist(trackId, playlistId) {

}
```

6. Add a `addTrack` function that adds a new track to the library.

```js
function addTrack(name, artist, album) {

}
```

Use the following uid function to create an id for the track:

```js
function uid() {
  return Math.floor((1 + Math.random()) * 0x10000).toString(16).substring(1);
}
```