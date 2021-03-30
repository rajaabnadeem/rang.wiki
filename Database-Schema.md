[DrawSQL Diagram](https://drawsql.app/app-academy-28/diagrams/rang#)


## `Users`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `username`        | varchar(20) | not null, unique          |
| `email`           | varchar(20) | not null, unique          |
| `first_name`      | varchar(20) | not null                  |
| `last_name`       | varchar(20) | not null                  |
| `password`.       | bytea       | not null                  |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- 'id' references the 'user_id' column in the `user_song` table (One-to-One relationship)
- 'id' references the 'playlist_id' column in the `Playlist` table (One-to-Many relationship)


## `user_songs`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `user_id `        | integer     | not null, foreign key     |
| `song_id`         | integer     | not null, foreign key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- 'user_id' references the 'id' column in the `Users` table (One-to-One relationship)
- 'song_id' references the 'id' column in the `Songs` table (One-to-One relationship)


## `Songs`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `name`            | varchar(20) | not null                  |
| `length`          | time        | not null                  |
| `artist_id`       | integer     | not null, foreign key     |
| `alubm_id`        | integer     | not null, foreign key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- 'id' references the 'song_id' column in the 'user_song' table (One-to-One relationship)
- 'id' references the 'song_id' column in the 'song_playlist' table (One-to-One relationship)
- 'artist_id' references the 'id' column in the `Artist` table (Many-to-One relationship)
- 'album_id' references the 'id' column in the `Artist` table (Many-to-One relationship)


## `Artists`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `name`            | varchar(20) | not null                  |
| `img`             | varchar(999)| not null                  |
| `bio`             | varchar(200)| not null                  |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- 'id' references the 'artist' column in the 'Songs' table (One-to-Many relationship)

## `Albums`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `name`            | varchar(20) | not null                  |
| `length`          | time        | not null                  |
| `album_art`       | varchar(999)| not null                  |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- 'id' references the 'album_id' column in the 'Songs' table (One-to-Many relationship)


## `Playlists`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `name`            | varchar(20) | not null                  |
| `description`     | varchar(999)| not null                  |
| `img`             | varchar(999)| not null                  |
| `user_id`         | integer     | not null, foreign key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- 'id' references the 'playlist_id' column in the 'user_playlists' table (One-to-One relationship)
- 'user_id' references the 'id' column in the 'Users' table (One-to-One relationship)


## `user_playlists`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `song_id`         | integer     | not null, foreign key     |
| `playlist_id`     | integer     | not null, foreign key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- 'song_id' references the 'id' column in the 'Songs' table (One-to-One relationship)
- 'playlist_id' references the 'id' column in the 'Playlists' table (One-to-One relationship)




