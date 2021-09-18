# Routes

Frontend Routes
* `/` - front page
* `/signup` - signup form to create an account
* `/login` - login form to login as existing user
* `/users/:userId` - user profile page showing all songs user has uploaded
* `/songs` - all songs
* `/songs/:songId` - shows a specific song page
* `/albums` - all albums
* `/albums/:albumId` - shows a specific album page
* `/albums/new` : Returns a new album form
* `POST /albums/new` : POST a new album and redirects you to `/albums/:id`
* `/upload` - upload a new track


# API Endpoints

Backend Routes
# `Homepage`
* `GET /` - Get homepage

# `users`
* `GET /api/users` - Returns all users
* `POST /api/users` - Signs up a new user. Redirects to homepage
* `GET /api/users/:id` - gets single user information

# `session`
* `POST /api/session` - Logs in a valid user
* `DELETE /api/session` - Logs out a user

# `songs`
* `GET /api/songs` - Returns a list of songs for a user for their profile page 
* `GET /api/songs/:id` - Returns the associated song page. If no page exist, redirects you back to `/songs`
If you are logged in and the owner of this song you can EDIT or DESTROY the song
* `POST /api/songs/` - Creates the song
* `POST /api/songs/edit/:id` - If you are the owner of the song you can edit the song information
* `DELETE /api/songs/:id` - Deletes the song

# `albums`
* `GET `/api/albums` - Returns a list of albus for a user
* `GET `/api/albums/:id` - Returns a specific album
* `GET /albums/new` - Returns a new album form
* `POST /api/albums/` - Create a new album and redirects you to `/albums/:id`
* `POST /api/albums/edit/:id` - If you are the owner of the album you can edit the album information
* `DELETE /api/albums/:id` - Deletes the album