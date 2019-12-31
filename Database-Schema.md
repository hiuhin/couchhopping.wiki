## `users`

| **column name** | **data type** | **details**  |
| ------------- |:-------------:| -----|
| `id`     | integer | not null, primary key |
| `username`     | string   |   not null, indexed, unique |
| `name` | string | not null |
| `status` | string | not null |
| `password_digest` |   string    |  not null |
| `spot_id`     | integer | not null, foreign_key |
| `session_token` | string | not null, indexed, unique|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


## `spots`

| **column name** | **data type** | **details**  |
| ------------- |:-------------:| -----|
| `id`     | integer | not null, primary key |
| `user_id`     | integer   |   indexed, foreign_key, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `user_id` references `users`


## `bookings`

| **column name** | **data type** | **details**  |
| ------------- |:-------------:| -----|
| `id`     | integer | not null, primary key |
| `user_id`     | integer   |   not null, indexed, foreign_key |
| `spot_id` |   integer    |  not null, indexed, foreign_key |
| `status` | string | not null |
|`start` | date | not null |
|`end` | date | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `user_id` references `users`
* `spot_id` references `spots`


## `reviews`

| **column name** | **data type** | **details**  |
| ------------- |:-------------:| -----|
| `id`     | integer | not null, primary key |
| `author_id`     | integer   |   not null, indexed, foreign_key |
| `recipient_id`     | integer   |   not null, indexed, foreign_key |
| `body` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `author_id` references `users`
* `recipient_id` references `users`
