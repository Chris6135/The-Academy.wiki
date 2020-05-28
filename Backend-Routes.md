## HTML
* `GET/ StaticPAgesController#root`

## API Endpoints

### users
* `GET /api/users/:id` - returns users: `id`, `username`, `lessonsWritten`, `commentsWritten` 
                       || _bonus:_ `likes`, `follows`, `followers` 
* `POST /api/users` - processes sign-in form and adds new user to Users table.

### sessions
* `POST /api/session` - logs in a user
* `DELETE /api/session` - logs out a user

### lessons
* `GET /api/lessons` - Lessons index. Pulls basic info from all lessons for routing and thumbnails. 
* `POST /api/lessons` - Processes new-lesson form and and a new lesson to the Lesssons table.
* `GET /api/lessons/:id` - Returns info for a lesson
* `PATCH /api/lessons/:id` - Edits a lesson
* `DELETE /api/session/:id` - Removes a lesson

### steps
* `GET /api/lessons/:lessonId/steps` - Returns all steps for a specific lesson 
* `POST /api/steps` - Processes new-steps form and and a new lesson to the Steps table.
* `GET /api/step/:id` - Returns an individual step (useful for preloading an edit form)
* `PATCH /api/step/:id` - Edits a step
* `DELETE /api/step/:id` - Removes a step

steps unested GET-Index request is ommitted. The nature of steps means that you would never want to see a list of steps from across lessons without the context of the lesson they were intended for. 


### comments 
* `GET /api/comments/` - Gathers relevant comments (filtered by `data`/`params`)
* `POST /api/comments` - Processes new-comment form and and a new lesson to the Comments table.
* `GET /api/comments/:id` - Returns info for a specific comment
* `PATCH /api/comments/:id` - Edits a comment
* `DELETE /api/comments/:id` - Removes a comment
