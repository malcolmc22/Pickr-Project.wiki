# Schema and Backend Routes 
## Database Schema 
![Pickr diagram (1)](https://github.com/malcolmc22/Pickr-Project/assets/138073963/0efd028c-72db-4d29-85cf-03189a05c44d)
![image](https://github.com/malcolmc22/Pickr-Project/assets/138073963/ecec4341-fae0-4714-91b2-ed70d4bb977c)

## Backend Routes  
### Users

`GET /api/users`

* Returns the information for all users 

`GET /api/users/:user_id`

* Returns the information for one user

### Sessions

`GET /api/auth/`

* Returns the information for the logged in user

`POST /api/auth/signup`

* Signs a new user up

`POST /api/auth/login`

* Logs in a user

`DELETE /api/auth/`

* Logs out a user

### Albums

`GET /api/albums/:user_id`

* Gets all the users albums

`PUT /api/albums/:user_id/:album_id`

* Updates the specified album

`POST /api/albums/:user_id/`

* Creates a new album

`DELETE /api/albums/:user_id/:album_id`

* Deletes the users album

### Photos

`GET /api/photos/:user_id`

* Gets all the users photos

`PUT /api/photos/:user_id/:photo_id`

* Updates the specified photo

`POST /api/photos/:user_id/`

* Creates a new photo

`DELETE /api/photos/:user_id/:photo_id`

* Deletes the users photo

### Likes

`GET /api/likes/:photo_id`

* Gets all of the likes of a photo

`DELETE /api/photos/:photo_id/:user_id`

* Deletes a like on a photo by the user

`POST /api/likes/:photo_id/:user_id`

* Like a photo by a user

### Comments

`GET /api/comments/:photo_id`

* Gets all of the comments of a photo

`PUT /api/comments/:photo_id/:user_id`

* Updates a users comment on a photo

`DELETE /api/comments/:photo_id/:user_id`

* Deletes a users comment on a photo 

`POST /api/comments/:photo_id/:user_id`

* Posts a new comment onto a photo

