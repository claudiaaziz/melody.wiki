# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `albums`
+ `GET /api/albums` - retrieve all albums (for search)
+ `GET /api/albums/:id` - retrieve a specific album by ID

### `artists`
+ `GET /api/artists` - retrieve all artists (for search)
+ `GET /api/artists/:id` - retrieve a specific artist by ID

### `songs`
+ `GET /api/songs` - retrieve all songs
+ `GET /api/songs/:id` - retrieve a specific song by ID

### `playlists`
+ `GET /api/playlists` - retrieve all of a specific users playlists
+ `GET /api/playlists/:id` - retrieve a specific playlist by ID
+ `POST /api/playlists` - create a new playlist
+ `PATCH /api/playlists/:id` - update a playlist by ID
+ `DELETE /api/playlists/:id` - delete a playlist by ID

### `playlist_songs`
+ `GET /api/playlist_songs` - retrieve all playlist songs
+ `GET /api/playlist_songs/:id` - retrieve a specific playlist song by ID
+ `POST /api/playlist_songs` - add a song to a playlist
+ `DELETE /api/playlist_songs/:id` - remove a song from a playlist by ID

## BONUS

### `followed_artists`
+ `GET /api/followed_artists` - retrieve all followed artists
+ `GET /api/followed_artists/:id` - retrieve a specific followed artist by ID
+ `POST /api/followed_artists` - follow a new artist
+ `DELETE /api/followed_artists/:id` - unfollow an artist by ID

### `liked_songs`
+ `GET api/liked_songs` - retrieve all liked songs
+ `GET api/liked_songs/:id` - retrieve a specific liked song by ID
+ `POST api/liked_songs` - create a new liked song
+ `DELETE api/liked_songs/:id` - unlike a song by ID