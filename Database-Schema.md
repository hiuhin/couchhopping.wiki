## `users`

| **column name** | **data type** | **details**  |
| ------------- |:-------------:| -----|
| `id`     | integer | not null, primary key |
| `username`     | string   |   not null, indexed, unique |
| `name` | string | not null |
| `status` | string | not null |
| `password_digest` |   string    |  not null |
| `session_token` | string | not null, indexed, unique|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* status includes "Accepting Guests" and "Not Accepting Guests"

## `cities`

| **column name** | **data type** | **details**  |
| ------------- |:-------------:| -----|
| `id`     | integer | not null, primary key |
| `name`     | integer | not null, indexed |
| `user_id`     | integer   |   not null, indexed, foreign_key, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `user_id` references `users`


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
| `body` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `author_id` references `users`
* `recipient_id` references `users`
