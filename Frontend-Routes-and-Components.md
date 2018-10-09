**Main Component**

* `Root`
  * `App`
  * `NavigationBar`
  * `Main Components`
  * `Footer`

* `Splash Page/User Authentication`
  * `/`
    * `Splash (home page, before home page)`
  * `/login`
    * `Sessionform`
  * `/signup`
    * `Sessionform`

* `Notes Organization (component)`
  * `/notes - A list of all Notes in order (chronological/sorted)`
    * `/new - Creating a new Note`
    * `/:noteId - Demonstrates an existing Note (chosen by Id)`
  * `/notebooks -  A list of all Notebooks in order (chronological/sorted)`
    * `/new - Creating a new Notebook`
    * `/:notebookId/notes - Demonstrates an existing Notebook (chosen by Id)`
  * `/tags -  A list of all tags in order (chronological/sorted)`
    * `/new - Creating a new Tag`
    * `/:tagId/notes - Demonstrates all the Notes with a specific tag (chosen tag)`


**Notes Organization (component)**
  */notes - A list of all Notes in order (chronological/sorted)
    * /new - Creating a new Note
    * /:noteId - Demonstrates an existing Note (chosen by Id)
  */notebooks -  A list of all Notebooks in order (chronological/sorted)
    * /new - Creating a new Notebook
    * /:notebookId/notes - Demonstrates an existing Notebook (chosen by Id)
  */tags -  A list of all tags in order (chronological/sorted)
    * /new - Creating a new Tag
    * /:tagId/notes - Demonstrates all the Notes with a specific tag (chosen tag)
