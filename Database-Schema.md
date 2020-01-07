## `users`

| **column name** | **data type** | **details**  |
| ------------- |:-------------:| -----|
| `id`     | integer | not null, primary key |
| `username`     | string   |   not null, indexed, unique |
| `city_id`    | integer  | not null, indexed, foreign key |
| `email`     | string   |   not null, indexed, unique |
| `name` | string | not null |
| `status` | string | not null |
| `password_digest` |   string    |  not null |
| `session_token` | string | not null, indexed, unique|
| `age`     | integer | |
| `job`     | integer | |
| `about_me`     | text | |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* city_id references `cities`
* status includes "Accepting Guests" and "Not Accepting Guests"

## `spots`

| **column name** | **data type** | **details**  |
| ------------- |:-------------:| -----|
| `id`     | integer | not null, primary key |
| `max_guests`     | integer | |
| `kid_friendly`     | boolean | |
| `pet_friendly`     | boolean | |
| `smoking`     | boolean | |
| `sleeping_arrangement`     | string | |
| `description` | text | |
| `user_id` | integer | not null, indexed, foreign_key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `sleeping_arrangement` includes "shared bed", "shared room", "public room", "private room"

## `cities`

| **column name** | **data type** | **details**  |
| ------------- |:-------------:| -----|
| `id`     | integer | not null, primary key |
| `name`     | string | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


## `direct_requests`

| **column name** | **data type** | **details**  |
| ------------- |:-------------:| -----|
| `id`     | integer | not null, primary key |
| `user_id`     | integer   |   not null, indexed, foreign_key |
| `host_id`     | integer   |   not null, indexed, foreign_key |
| `status` | string | not null |
|`start` | date | not null |
|`end` | date | not null |
|`message` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `user_id` references `users`
* `host_id` references `users`
* status includes "Pending" and "Accepted"

## `indirect_requests`

| **column name** | **data type** | **details**  |
| ------------- |:-------------:| -----|
| `id`     | integer | not null, primary key |
| `user_id`     | integer   |   not null, indexed, foreign_key |
| `host_id`     | integer   |   indexed, foreign_key |
| `city_id`     | integer   |   not null, indexed, foreign_key |
| `status` | string | not null |
|`start` | date | not null |
|`end` | date | not null |
|`message` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `user_id` references `users`
* `host_id` references `users`
* `city_id` references `cities`
* status includes "Pending" and "Accepted"

## `references`

| **column name** | **data type** | **details**  |
| ------------- |:-------------:| -----|
| `id`     | integer | not null, primary key |
| `author_id`     | integer   |   not null, indexed, foreign_key |
| `recipient_id`     | integer   |   not null, indexed, foreign_key |
| `host` | boolean | not null | not null |
| `body` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `author_id` references `users`
* `recipient_id` references `users`
* `host` with a `true` value indicates that reviews are written by a host to a guest. A `false` value indicates that reviews are written by a guest to a host
