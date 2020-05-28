Our components are organized as follows: 

* `Root`
  * `App`
    * `NavBar`
    * (Main Component goes here)
    * `Footer`

The following routes, defined in App, will render components between the `NavBar` and `footer`.
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/lesson/new`
  * `lessonForm`
* `/lesson/edit/lesson:id`
  * `lessonEditor`
note: lesson creator has button to create a new step. The new step is then accessible via route from the lessonseEditor
    * `/step/:id`
      * `stepEditor`
  * `/lesson`
* `/lesson/:lessonId`
  * `lessonPage`
    * `stepIndex`
      * `stepIndexItem`
    * `commentIndex`
      *  `commentIndexItem`
    * `commentNewForm`
    * `adminComponent` (If author)
* `/user/:userId`
  * `userShow`
    * `/user/:userId/drafts`
      * `unpublishedLessons`
    * `/user/:userId/edit`
      * `userEditForm`
* `/projects/search/:query`
  * `projectIndex`