# `Users`
|column_name       |  data type  |  details                   |
|------------------|-------------|----------------------------|
| `id`             |  integer    |  not null, primary key     |
| `email`          |  string     |  not null, indexed, unique |
| `username`       |  string     |  not null, limit: 15       |
| `password_digest`|  string     |  not null                  |
| `session_token`  |  string     |  not null, indexed, unique |
| `created_at`     |  datetime   |  not null                  |
| `updated_at`     |  datetime   |  not null                  |
* index on `email, unique: true`
* index on `session_token, unique: true`
//Index on foreign keys and things you will frequently search by

# `Services`
|column_name       |  data type  |  details                   |
|------------------|-------------|----------------------------|
| `id`             |  integer    |  not null, primary key     |
| `name`           |  string     |  not null, indexed, unique |
* index on `name unique: true`
* index on `year`

# `Anime`
|column_name       |  data type  |  details                   |
|------------------|-------------|----------------------------|
| `id`             |  integer    |  not null, primary key     |
| `name`           |  string     |  not null, indexed, unique |
| `description`    |  text       |  not null                  |
| `service_id`     |  integer    |  not null, indexed,        |
| `year`           |  text       |  not null, indexed,        |
* index on `name unique: true`
* index on `year`
* index on 'service_id'

# `Episodes`
|column_name       |  data type  |  details                   |
|------------------|-------------|----------------------------|
| `id`             |  integer    |  not null, primary key     |
| `name`           |  string     |  not null, indexed, unique |
| `description`    |  text       |  not null                  |
| `anime_id`       |  integer    |  not null, indexed,        |
| `started`        |  boolean    |                            |
| `watch_time`     |  integer    |                            |
* index on `name unique: true`
* index on `anime_id`

# `Comments`
|column_name       |  data type  |  details                   |
|------------------|-------------|----------------------------|
| `id`             |  integer    |  not null, primary key     |
| `username`       |  string     |  not null, indexed, unique |
| `body`           |  text       |  not null                  |
| `episode_id`     |  integer    |  not null, indexed,        |
* index on `name unique: true`
* index on `episode_id`

# `Watchlists`
|column_name       |  data type  |  details                   |
|------------------|-------------|----------------------------|
| `id`             |  integer    |  not null, primary key     |
| `watcher_id`     |  integer    |  not null, indexed         |
| `watched_id`     |  integer    |  not null, indexed         |
| `created_at`       |  integer    |  not null, indexed         |
| `updated_id`     |  integer    |  not null, indexed         |
* index on `watcher_id`
* index on 'watched_id'
* index on `[:watched_id, :watcher_id], unique: true`
* `watcher_id` refers to `users`
* `watched_id` refers to `anime`
//This will be a joins table for the many to many relationships of users and anime to create a watchlist

# `Genres`
|column_name       |  data type  |  details                   |
|------------------|-------------|----------------------------|
| `id`             |  integer    |  not null, primary key     |
| `name`           |  text       |  not null, indexed, unique |
| `created_at`     |  datetime   |  not null                  |
| `updated_at`     |  datetime   |  not null                  |
* index on `name`

# `Filters`
|column_name       |  data type  |  details                   |
|------------------|-------------|----------------------------|
| `id`             |  integer    |  not null, primary key     |
| `filtered_id`    |  text       |  not null, indexed         |
| `filter_id`      |  text       |  not null, indexed         |
| `created_at`     |  datetime   |  not null                  |
| `updated_at`     |  datetime   |  not null                  |
* index on `filtered_id`
* index on `filter_id`
* index on `[:filter_id, :filtered_id], unique: true`
* `filtered_id` refers to `anime`
* `filter_id` refers to `genre`
//This will be a joins table for the many to many relationships of anime and genres to create a watchlist




