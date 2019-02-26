
# Database Schema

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

* `user_id`, foreign key
* `album_id`, foreign key


### `Albums`

 Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `user_id`         | integer   | not null, unique, indexed      |
| `name`            | string    | not null, unique               |
| `description`     | text      |                                |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `user_id`, foreign key

### `Comments`

 

Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `author_id`       | integer   | not null, unique, indexed      |
| `photo_id`        | integer   | not null, unique, indexed      |
| `body`            | string    | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `author_id`, foreign key
* `photo_id`, foreign key

### `Tags`

 Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `name`            | string    | not null                       |
| `created_at`      | datetime  | not null                       |


# Joins Tables

### `AlbumPhotos`

 Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `album_id`              | integer   | not null |
| `photo_id`              | integer   | not null |

* `album_id`, foreign key
* `photo_id`, foreign key

### `PhotoTags`

 Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `tag_id`              | integer   | not null |
| `photo_id`              | integer   | not null |

* `tag_id`, foreign key
* `photo_id`, foreign key
