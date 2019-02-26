## HTML

* `GET / StaticPagesController#root`

## API EndPoints

### `users`

| Route                | Description            |
| -------------------- |:--------------------:|
| `GET /api/users`     | shows user's photos  |
| `POST /api/users`    | sign's up a user     | 


### `session`

| Route                     | Description      |
| ------------------------- |:-------------:|
| `POST /api/session`       | logs in user  |
| `DELETE /api/sessions`    | logs out user | 


### `photos`

| Route                           | Description                               |
| ------------------------------- |:-------------------------------------:|
| `GET /api/photos`               | shows all photos                      |
| `GET /api/photos/:id`           | shows a specific photo                |
| `POST /api/photos`              | creates a photos                      |
| `POST /api/photos/:id`          | edits a photo                         |
| `PATCH /api/photos/:id`         | updates a photo                       |
| `DELETE /api/photos/:id`        | deletes a photo                       |
| `GET /api/users/:user_id/photos`| shows all of a specific user's photos |


### `albums`

| Route                                  | Description                              |
| ---------------------------------------|:-------------------------------------:|
| `GET /api/users/:user_id/albums`       | shows all of a user's albums          |
| `GET /api/users/:user:id/albums/:id`   | shows a specific user's album         |
| `POST /api/users/:user_id/albums`      | creates an album                      |
| `PATCH /api/users/:user_id/albums/:id` | edits an album                        |
| `DELETE /api/users/:user_id/:id`       | deletes an album                      |


### `comments`

| Route                                  | Description                               |
| ---------------------------------------|:-------------------------------------:|
| `POST /api/photos/:photo_id/comments`  | creates a new comment                 |
| `DELETE /api/photos/:photo_id/comments`| deletes a comment                     |

### `tags`

| Route                                  | Description                               |
| ---------------------------------------|:-------------------------------------:|
| `POST /api/photos/:photo_id/tags`  | tags a photo                |
| `DELETE /api/photos/:photo_id/tags`| removes tag from photo      |