# Diagram
![image](https://github.com/MichaelLuuTrong/glimmr/assets/117414348/dcdfb31e-f73e-4fc0-8897-0167bc9f9215)


# Schema

## `users`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| email       | varchar    | not null, unique          |
| username | varchar | not null, unique |
| hashed_password | varchar | not null, unique |
| first_name | varchar | not null |
| last_name | varchar | not null |
| bio | varchar ||
| profile_photo | varchar | not null  |
| cover_photo | varchar | not null |

## `photos`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id   | integer   | not null, foreign key    |
| photo   | varchar    | not null       |
| title   | varchar   | not null |
| description | varchar | not null |
| taken_at | timestamp | not null |
| created_at | timestamp | not null

* `user_id` references `users` table

## `comments`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id   | integer   | not null, foreign key    |
| photo_id   | integer   | not null, foreign key    |
| text   | varchar    | not null       |
| created_at| timestamp | not null |
| updated_at| timestamp | not null |
* `user_id` references `users` table
* `photo_id` references `photos` table

## `favorites`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id   | integer   | not null, foreign key    |
| post_id   | integer   | not null, foreign key    |    |
| created_at| timestamp | not null |
* `user_id` references `users` table
* `photo_id` references `photos` table

## `albums`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id   | integer   | not null, foreign key    |
| title | integer | not null |
* `user_id` references `users` table

## `albums_photos`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| album_id  | integer   | not null, foreign key    |
| photo_id | integer | not null, foreign key |
* `album_id` references `albums` table
* `photo_id` references `photos` table

