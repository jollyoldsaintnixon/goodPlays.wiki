| User            |           |                    |
|-----------------|-----------|--------------------|
| username        | string    | null:false, unique |
| session_token   | string    | null:false, unique |
| id              | integer   | null:false, unique |
| password_digest | string    | null:false, unique |

| game         |        |            |
|--------------|--------|------------|
| title        | string | null:false | unique with developer_id
| summary      | text   |            |
| release date | date   |            |
| developer_id | integer|            | indexed

| developer |        |            |
|-----------|--------|------------|
| name      | string | null:false |
| summary   | text   |            |

| developer_review |         |            |
|------------------|---------|------------|
| user_id          | integer | null:false | indexed
| developer_id     | integer | null:false | indexed
| title            | string  | null:false | 
| body             | text    | null:false |

| game_review |         |            |
|-------------|---------|------------|
| user_id     | integer | null:false | indexed
| game_id     | integer | null:false | indexed
| title       | string  | null:false |
| body        | text    | null:false |

| game_rack |                   |            |
|-----------|-------------------|------------|
| user_id   | integer           | null:false | indexed
| game_id   | integer           |            | indexed
* join table for games that a user likes

| genre       |        |            |
|-------------|--------|------------|
| title       | string | null:false | unique
| description | text   |            |
* going to probably choose from a list

| genre_to_game |         |            |
|---------------|---------|------------|
| game_id       | integer | null:false | indexed
| genre_id      | integer | null:false | indexed
* join table linking games to genres
* each game can have more than one
