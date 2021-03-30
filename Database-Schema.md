[DrawSQL Diagram](https://drawsql.app/app-academy-28/diagrams/rang#)


## `Users`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `username`        | varchar(20) | not null, unique          |
| `first_name`      | varchar(20) | not null                  |
| `last_name`       | varchar(20) | not null                  |
| `password`.       | bytea       | not null                  |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- 'id' references the 'user_id' column in the `users_songs` table (One-to-Many relationship)
- 'id' references the 'playlist_id' column in the `Playlist` table (One-to-Many relationship)


## `users_songs`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `user_id `        | integer     | not null, foreign key     |
| `song_id`         | integer     | not null, foreign key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- 'user_id' references the 'id' column in the `Users` table (Many-to-One relationship)
- 'song_id' references the 'id' column in the `Songs` table (Many-to-One relationship)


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

- 'id' references the 'song_id' column in the 'users_songs' table (One-to-Many relationship)
- 'id' references the 'song_id' column in the 'songs_playlists' table (One-to-Many relationship)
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

- 'id' references the 'artist_id' column in the 'Songs' table (One-to-Many relationship)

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

- 'id' references the 'playlist_id' column in the 'users_playlists' table (One-to-Many relationship)
- 'user_id' references the 'id' column in the 'Users' table (Many-to-One relationship)


## `users_playlists`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `song_id`         | integer     | not null, foreign key     |
| `playlist_id`     | integer     | not null, foreign key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- 'song_id' references the 'id' column in the 'Songs' table (Many-to-One relationship)
- 'playlist_id' references the 'id' column in the 'Playlists' table (Many-to-One relationship)




