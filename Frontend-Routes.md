# **Frontend Routes**
* #### `/`
  * `Splash`
* #### `/login`
  * `SessionForm`
* #### `/signup`
  * `SessionForm`
* #### `/client/notes`
  * `Menu`
  * `NotesIndex`
    * NotesIndexItems`
      * `NotesIndexItemShow` &mdash; first note, as default
* #### `/client/notebooks`
  * `NotebooksIndex`
    * `NotebooksIndexItem`
* #### `/client/notebooks/:notebookTitle/:id`
  * `NotesIndex` &mdash; for selected notebook
    * `NotesIndexItemShow` &mdash; first note, as default
* #### `/tags`
  * `TagIndex`
    * `TagIndexItem`
* #### `/tags/:id`
  * `TagIndexItem`
  * `NoteIndex` &mdash; filtered by taggings
    * `NoteIndexItem`