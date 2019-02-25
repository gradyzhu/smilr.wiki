## HTML

## API EndPoints

## `users`

| Route        | Details        |
| ------------- |:-------------:|
| `GET /api/users`     |  shows user's photos |
| `POST /api/users`    | centered      | 


## `session`

| Route        | Details        |
| ------------- |:-------------:|
| `POST /api/session`     | logs in user |
| `DELETE /api/sessions`    | logs out user | 


## `photos`

| Route                           | Details                               |
| ------------------------------- |:-------------------------------------:|
| `GET /api/photos`               | shows all photos                      |
| `GET /api/photos/:id`           | shows a specific photo                |
| `POST /api/photos`              | creates a photos                      |
| `POST /api/photos/:id`          | edits a photo                         |
| `PATCH /api/photos/:id`         | updates a photo                       |
| `DELETE /api/photos/:id`        | deletes a photo                       |
| `GET /api/users/:user_id/photos`| shows all of a specific user's photos |
