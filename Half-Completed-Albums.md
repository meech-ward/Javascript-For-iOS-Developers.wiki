```js
const library = {
  tracks: { t01: { id: "t01",
                   name: "Code Monkey",
                   artist: "Jonathan Coulton",
                   album: "Thing a Week Three" },
            t02: { id: "t02",
                   name: "Model View Controller",
                   artist: "James Dempsey",
                   album: "WWDC 2003"},
            t03: { id: "t03",
                   name: "Four Thirty-Three",
                   artist: "John Cage",
                   album: "Woodstock 1952"}
          },
  playlists: { p01: { id: "p01",
                      name: "Coding Music",
                      tracks: ["t01", "t02"]
                    },
               p02: { id: "p02",
                      name: "Other Playlist",
                      tracks: ["t03"]
                    }
             }
}

function printPlaylists() {
  const playlists = library.playlists;
  for (playlist in playlists) {
    const name = playlists[playlist].name;
    const numberOfTracks = playlists[playlist].tracks.length;
    console.log(`${playlist}: ${name} - ${numberOfTracks} tracks`);
  }
}
printPlaylists();


function printTracks() {
  const tracks = library.tracks;
  for (track in tracks) {
    const name = tracks[track].name;
    const album = tracks[track].album;
    console.log(`${track}: ${name} - (${album})`);
  }
}
printTracks();

// prints a list of tracks for a given playlist, in the form:
// p01: Coding Music - 2 tracks
// t01: Code Monkey by Jonathan Coulton (Thing a Week Three)
// t02: Model View Controller by James Dempsey (WWDC 2003)

function printPlaylist(playlist) {
  const playlists = library.playlists;
  const name = playlists[playlist].name;
  
}
printPlaylist("p01");


// adds an existing track to an existing playlist
function addTrackToPlaylist(trackId, playlistId) {

}


// generates a unique id
// (use this for addTrack and addPlaylist)

function uid() {
  return Math.floor((1 + Math.random()) * 0x10000).toString(16).substring(1);
}


// adds a track to the library
function addTrack(name, artist, album) {

}
```