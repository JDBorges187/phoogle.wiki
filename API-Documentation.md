# API Documentation

## Auth

### `GET /api/auth/`
 * Authenticates user on every page

### `POST /api/auth/login`
 * Takes the form with user credentials and validates it against the information stored in the database
 * { email: 'valid@email.co', password: 'password'}

### `POST /api/auth/signup`
 * Takes the form with user credentials and creates a new user in the database
 * `{ first_name: 'First Name', last_name: 'Last Name', email: 'email@email.com', password: 'password', confirm_password: 'password'}`

## `GET /api/auth/logout`
 * Logs out the user

## Photos

### `GET /api/photos`
 * Returns all of the current users photos

### `POST /api/photos`
 * Adds an uploaded photo to the database

### `GET /api/photos/:id`
 * Returns photo details for a single photo matching the photo id.

### `DELETE /api/photos/:id`
 * Delete photo from the database

## Albums

### `POST /api/albums`
 * Creates a new album

### `GET /api/albums` (Bonus)
 * Return all albums owned by user

### `PATCH /api/albums/:id` 
 * Modify an existing album with list of photos to add and remove.

### `DELETE /api/albums/:id`
 * Deletes an existing album


## Sharing

### `POST /api/shared`
 * Takes an existing album and converts to shared album

### `GET /api/shared` 
 * Displays all of users shared album

### `PATCH /api/shared/:id`
 * Add or delete users an album is shared with

### `DELETE /api/shared/:id`
 * Deletes a shared album and cascades to user connections.

## Favorites
### `POST /api/favorites`
 * Takes an existing photo and makes it a favorite

### `GET /api/favorites`
 * Displays all favorite photos

### `DELETE /api/favorites/:id`
 * Removes a photo from your favorites

