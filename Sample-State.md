```js
{
  entities: {
    users: {
      11: {
        id: 11,
        username: 'claudia',
        email: 'claudia@gmail.com',
        demoUser: true,
        likedSongs: [1, 2, 3],
        followedArtists: [1, 2],
        playlists: [1, 2]
      },
      22: {
        id: 22,
        username: 'nico',
        email: 'nico@gmail.com',
        demoUser: false,
        likedSongs: [11, 5, 3],
        followedArtists: [9, 6],
        playlists: [3, 2]
      }
    },
    artists: {
      1: {
        id: 1,
        name: 'Sami',
        songs: [1]
      },
      2: {
        id: 2,
        name: 'Saad',
        songs: [2]
      }
    },
    albums: {
      1: {
        id: 1,
        title: 'Sun',
        artistId: 1,
        releaseYear: 2022,
        albumCoverUrl: 'Sun_album_cover.png',
        songs: [1]
      },
      2: {
        id: 2,
        title: 'Saturn',
        artistId: 2,
        releaseYear: 2021,
        albumCoverUrl: 'Saturn_album_cover.png',
        songs: [2]
      }
    },
    songs: {
      1: {
        id: 1,
        title: 'Moon',
        artistId: 3,
        albumId: 2
      },
      2: {
        id: 2,
        title: 'Luna',
        artistId: 2,
        albumId: 1
      }
    },
    playlists: {
      1: {
        id: 1,
        name: 'Playlist 1',
        userId: 3,
        songs: [1, 2]
      },
      2: {
        id: 2,
        name: 'Playlist 2',
        userId: 4,
        songs: [1, 5]
      }
    },
    likedSongs: {
      1: {
        id: 1,
        userId: 1,
        songId: 1
      },
      2: {
        id: 2,
        userId: 1,
        songId: 2
      }
    },
    followedArtists: {
      1: {
        id: 1,
        userId: 1,
        artistId: 1
      },
      2: {
        id: 2,
        userId: 4,
        artistId: 2
      }
    },
    playlistSongs: {
      1: {
        id: 1,
        playlistId: 1,
        songId: 1
      },
      2: {
        id: 2,
        playlistId: 1,
        songId: 2
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 11 }
}
```