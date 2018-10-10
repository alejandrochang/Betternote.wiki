## **HTML**
* GET / StaticPagesController #root

## API Endpoints

**`users`**
* GET /api/users - User Sign Up form 
* POST /api/users - Signs up a new user (create user)
* GET /api/users/user_id/tags - Returns all of the tags belonging to a specific user


**`session`**
* POST /api/users - Log in/Sign In (create session)
* DELETE /api/users - Log out (delete session)

**`notes`**
* GET /api/notes - Returns all notes for a particular user
* POST /api/notes - Creates a new note
* PATCH /api/notes/:id - Allows a user to edit a note
* GET /api/notes/:id - Returns a specific (unique) note
* DELETE /api/notes/:id - Removes a note (destroy)
* POST /api/notes/:note_id/tags - Creates a new tag (create)


**`notebooks`**
* GET /api/notebooks - returns all the notebooks of a particular user
* POST /api/notebooks - Creates a new notebook
* GET /api/notebooks/:id - Returns a specific (unique) notebook
* GET /api/notebooks/:id/notes - Returns all notes of a specific Notebook
* DELETE /api/notebooks/:id - Removes a Notebook (destroy)


**`tags`**
* DELETE /api/tags/:id - Removes a tag (destroy)