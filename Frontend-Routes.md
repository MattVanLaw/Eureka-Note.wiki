# **Frontend Routes**
* #### `/`
  * `Splash`
* #### `/login`
  * `SessionForm`
* #### `/registration`
  * `SessionForm`
* #### `/notes`
  * `NoteIndex`
    * `NoteIndexItem`
  * `NotebookIndexItem` &mdash; first notebook
* #### `/notebooks`
  * `NotebookIndex`
    * `NotebookIndexItem`
* #### `/notebook/:id`
  * `NoteIndexItem` &mdash; for selected notebook
* #### `/tags`
  * `TagIndex`
    * `TagIndexItem`
* #### `/tags/:id`
  * `TagIndexItem`
  * `NoteIndex` &mdash; filtered by taggings
    * `NoteIndexItem`