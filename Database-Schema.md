Database Schema

# Postgres Database Schema

## `users`
| **column name**       | **data type** | **details**                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |   
| `demo_user`       | boolean   | not null, indexed, unique |               
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many :liked_songs`
+ `has_many :followed_artists`
+ `has_many :playlists`

## `artists`
| **column name**       | **data type** | **details**                   |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `name`            | string    | not null, indexed              |           
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `name`
+ `has_many :songs`
+ `has_many :albums`

## `albums`
| **column name**       | **data type** | **details**                   |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `title`              | string    | not null                       |
| `artist_id`          | bigint    | not null, indexed, foreign key |
| `release_year`       | integer   | not null                       |
| `album_cover_url`    | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `title`
+ `belongs_to :artist`
+ `has_many :songs`

## `songs`
| **column name**       | **data type** | **details**                   |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `title`              | string    | not null                       |
| `artist_id`          | bigint    | not null, indexed, foreign key |
| `album_id`           | bigint    | not null, indexed, foreign key |
| `song_cover_url`     | string    | not null                       |
| `song_url`           | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `artist_id` references `artists`
+ `belongs_to :artist`
+ `belongs_to :album`

## `playlists`
| **column name**       | **data type** | **details**                   |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `name`            | string    | not null                       |   
| `user_id`         | bigint    | not null, indexed, foreign key |        
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `user_id`
+ `belongs_to :user`
+ `has_many :playlist_songs`

## `liked_song`
| **column name**       | **data type** | **details**                   |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          | 
| `user_id`         | bigint    | not null, indexed, foreign key | 
| `song_id`         | bigint    | not null, indexed, foreign key |               
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `[user_id, song_id], unique: true`
+ `belongs_to :user`
+ `belongs_to :song`

## `liked_songs_playlist`
| **column name**       | **data type** | **details**                   |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          | 
| `user_id`         | bigint    | not null, indexed, foreign key | 
| `liked_song_id`   | bigint    | not null, indexed, foreign key |
| `playlist_id`     | bigint    | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `[user_id, liked_song_id], unique: true`
+ index on `[playlist_id, liked_song_id], unique: true`

## `followed_artists`
| **column name**       | **data type** | **details**                   |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          | 
| `user_id`         | bigint    | not null, indexed, foreign key | 
| `artist_id`       | bigint    | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `[user_id, artist_id], unique: true`
+ `belongs_to :user`
+ `belongs_to :artist`

## `playlist_songs`
| **column name**       | **data type** | **details**                   |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          | 
| `playlist_id`     | bigint    | not null, indexed, foreign key | 
| `song_id`         | bigint    | not null, indexed, foreign key |               
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `[playlist_id, song_id], unique: true`
+ `belongs_to :playlist`
+ `belongs_to :song`