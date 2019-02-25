
# Schema

### `User`

 Column            | Data Type | Details                         |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `username`        | string    | not null, unique, indexed      |
| `email`           | string    | not null, unique, indexed      |
| `password_digest` | string    | not null                       |
| `session_token`   | string    | not null, unique, indexed      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `username`, unique
* `email`, unique
* `session_token`, unique

### `Photos`

 Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `user_id`         | integer   | not null, unique, indexed      |
| `album_id`        | integer   | indexed                        |
| `description`     | text      |                                |
| `title`           | string    | not null                       |
| `date_taken`      | datetime  |                                |
| `date_uploaded`   | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `user_id`, unique, foreign key
* `album_id`, unique, foreign key


### `Albums`

 Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `user_id`         | integer   | not null, unique, indexed      |
| `name`            | string    | not null, unique               |
| `description`     | text      |                                |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `user_id`, unique, foreign key
* `name`, unique

### `Comments`

 

Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `author_id`       | integer   | not null, unique, indexed      |
| `photo_id`        | integer   | not null, unique, indexed      |
| `body`            | string    | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `author_id`, unique, foreign key
* `photo_id`, unique, foreign key

### `Tags`

 Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `name`            | string    | not null                       |
| `created_at`      | datetime  | not null                       |

* `photo_id`, unique, foreign key



## Joins Tables

### `Album Photos`

 Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `album_id`              | integer   | not null |
| `photo_id`              | integer   | not null |


### `Photo Tags`

 Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `tag_id`              | integer   | not null |
| `photo_id`              | integer   | not null |
| `created_at`      | datetime  | not null                       |
