# Database Schema

## User

| Columns        | datatype  | details              |
|----------------|-----------|----------------------|
| id             | int       | not null,primary key |
| username       | varchar   | not null             |
| email          | varchar   | not null             |
| hashedPassword | varbinary | not null             |
| created_at     | timestamp | not null             |
| updated_at     | timestamp | not null             |

## Songs

| Columns    | datatype  | details              |
|------------|-----------|----------------------|
| id         | int       | not null,primary key |
| name       | varchar   | not null             |
| genre      | JSON      | not null             |
| user_id    | int       | not null, FK         |
| album_id   | int       | not null, FK         |
| created_at | timestamp | not null             |
| updated_at | timestamp | not null             |

## Albums

| Columns    | datatype  | details              |
|------------|-----------|----------------------|
| id         | int       | not null,primary key |
| name       | varchar   | not null             |
| user_id    | int       | not null, FK         |
| created_at | timestamp | not null             |
| updated_at | timestamp | not null             |

## PlayLists

| Columns    | datatype  | details              |
|------------|-----------|----------------------|
| id         | int       | not null,primary key |
| name       | varchar   | not null             |
| user_id    | int       | not null, FK         |
| created_at | timestamp | not null             |
| updated_at | timestamp | not null             |


## Playlists_Songs_bridge

| Columns     | datatype  | details              |
|-------------|-----------|----------------------|
| id          | int       | not null,primary key |
| playlist_id | int       | not null, FK         |
| Song_id     | int       | not null, FK         |
| created_at  | timestamp | not null             |
| updated_at  | timestamp | not null             |


