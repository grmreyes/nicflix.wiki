## `users`
| **column name**       | **data type** | **details**|
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true`
* index on `session_token, unique: true`

## `movies`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `title`       | string    | not null, indexed     |
| `description` | text      | not null              |
| `runtime`     | string    | not null              |
| `rating`      | string    | not null              |
| `year`        | integer   | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* index on `title`

## `actors`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `first_name` | string    | not null, indexed     |
| `last_name`  | text      | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

* index on `first_name`
* index on `last_name`

## `genres`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null, indexed, unique     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

* index on `name, unique: true`

## `castings`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `movie_id`   | string    | not null, indexed     |
| `actor_id`   | string    | not null, indexed     |
| `ord`        | integer   | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

* index on `movie_id`
* index on `actor_id`
* `actor_id` references `actors`
* `movie_id` references `movies`

## `labels`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `movie_id`   | string    | not null, indexed     |
| `genre_id`   | string    | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

* index on `movie_id`
* index on `genre_id`
* `genre_id` references `genres`
* `movie_id` references `movies`

## `lists`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `movie_id`   | string    | not null, indexed     |
| `user_id`    | string    | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

* index on `movie_id`
* index on `user_id`
* `user_id` references `users`
* `movie_id` references `movies`

## `comments`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `movie_id`   | string    | not null, indexed     |
| `user_id`    | string    | not null, indexed     |
| `body`       | text      | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

* index on `movie_id`
* index on `user_id`
* `user_id` references `users`
* `movie_id` references `movies`




