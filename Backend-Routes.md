# **Backend Routes**

## **HTML**
* `GET /` `StaticPagesController#root`

## **API Endpoints**

### **`users`**
* `POST /api/users` &mdash; sign up

### **`session`**
* `POST /api/session` &mdash; login
* `DELETE /api/session` &mdash; logout

### **`notebooks`**
* `GET /api/notebooks` &mdash; returns current user's notebooks
* `GET /api/notebooks/:id` &mdash; returns notebook with notes
* `POST /api/notebooks` &mdash; creates a notebook
* `PATCH /api/notebooks/:id` &mdash; edits notebook
* `DELETE /api/notebooks/:id` &mdash; deletes notebook

### **`notes`**
* `GET /api/notes` &mdash; returns current user's notes
* `GET /api/notes/:id` &mdash; returns a note
* `POST /api/notes` &mdash; creates a note
* `PATCH /api/notes/:id` &mdash; edits a note
* `DELETE /api/notes/:id` &mdash; deletes a note

### **`tags`**
* `GET /api/tags` &mdash; returns all tags
* `GET /api/tags/:id` &mdash; returns tag with all relevant notes
* `POST /api/tags` &mdash; creates new tag
* `PATCH /api/tags/:id` &mdash; edits tag
* `DELETE /api/tags/:id` &mdash; deletes tag

### **`taggings`**
* `POST /api/taggings` &mdash; creates tagging
* `DELETE /api/taggings` &mdash; deletes tagging