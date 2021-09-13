# Routes

## `/users/signin`
The login form
* `GET /signin` : Returns an HTML form page
* `POST /signin` : Logs in the user. Redirects to homepage

## `/users/signup`
This page has a form for a new user
* `GET /signup` : Gets you the sign up form
* `POST /signup` : Creates your account and submits it. Redirects to homepage

## `/users/signout`
Button on top nav bar to signout
* `POST /signout` : Destroys your session permissions back to guest

## `/`
Homepage
* `GET /` : Get homepage

## `/songs`
* `GET /songs` : Returns a list of songs

## `/albums/:albumId`
* `GET /albums/new` : Returns a new album form
* `POST /albums/new` : POST a new album and redirects you to `/albums/:id`

## Songs
## `/songs/:id`
* `GET /songs/` : Gets the user's songs for their profile page 
* `GET /songs/:id` : Returns the associated song page. If no page exist, redirects you back to `/songs`
If you are logged in and the owner of this song you can EDIT or DESTROY the question
* `POST /songs/edit/:id` : If you are the owner of the song you can edit the song information
* `POST /songs/:id` : DESTROY the song