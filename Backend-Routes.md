# Backend Routes

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `artists`
+ `GET /api/artists` - retrieve all artists
+ `GET /api/artists/:id` - retrieve a specific artist by ID

### `albums`
+ `GET /api/albums` - retrieve all albums
+ `GET /api/albums/:id` - retrieve a specific album by ID

### `playlists`
+ `GET /api/playlists` - retrieve all playlists
+ `GET /api/playlists/:id` - retrieve a specific playlist by ID
+ `POST /api/playlists` - create a new playlist
+ `PATCH /api/playlists/:id` - update a playlist by ID
+ `DELETE /api/playlists/:id` - delete a playlist by ID