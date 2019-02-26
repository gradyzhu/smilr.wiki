# Navigation

1. [Database Schema](https://github.com/gradyzhu/smilr/wiki/Schema/_edit#user)
2. [Joins Tables](https://github.com/gradyzhu/smilr/wiki/Schema/_edit#joins-tables)

# Database Schema

### `user`

|Column            | Data Type | Details                         |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `username`        | string    | not null, unique, indexed      |
| `email`           | string    | not null, unique, indexed      |
| `password_digest` | string    | not null                       |
| `session_token`   | string    | not null, unique, indexed      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

### `photos`

 Column            | Data Type | Details                                      |
|-------------------|-----------|--------------------------------             |
| `id`              | integer   | not null, primary key, indexed              |
| `user_id`         | integer   | not null, unique, indexed, foreign key      |
| `album_id`        | integer   | indexed, foreign key                        |
| `title`           | string    |                                             |
| `description`     | text      |                                             |
| `date_taken`      | datetime  |                                             |
| `date_uploaded`   | datetime  | not null                                    |
| `updated_at`      | datetime  | not null                                    |

* `user_id` foreign key references `users`
* `album_id` foreign key references `albums`

### `albums`

 Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `user_id`         | integer   | not null, unique, indexed, foreign key   |
| `name`            | string    | not null, unique               |
| `description`     | text      |                                |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `user_id` foreign key references `users`

### `comments`

 

Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `author_id`       | integer   | not null, unique, indexed, foreign key      |
| `photo_id`        | integer   | not null, unique, indexed, foreign key      |
| `body`            | string    | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `author_id` foreign key references `users`
* `photo_id` foreign key references `photos`


### `tags`

 Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `name`            | string    | not null                       |
| `created_at`      | datetime  | not null                       |


# Joins Tables

### `album_photos`

 Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `album_id`              | integer   | not null, indexed, foreign key, unique |
| `photo_id`              | integer   | not null, indexed, foreign key, unique |

* `album_id` foreign key references `albums`
* `photo_id` foreign key references `photos`

### `taggings`

 Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `tag_id`              | integer   | not null, indexed, foreign key, unique|
| `photo_id`              | integer   | not null, indexed, foreign key, unique |

* `tag_id` foreign key references `tags`
* `photo_id` foreign key references `photos`
