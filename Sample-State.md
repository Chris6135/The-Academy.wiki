
     {
     entities: {
         lesson: {
                1: {
                  id:1,
                  authorId: 1,
                  title: "How to make a Lesson",
                  body: "a quick intro on how to make lessons",
                  category: "getting_started"
                  published: true,
                  createdAt: datetime
                  updatedAt: datetime
                  steps: [1,2,3],
                  comments:[1,2]
                   }
                 }, 
         steps: {
                1: {
                  id: 1,
                  lessonId: 1
                  title: " Step 1 - concept" ,
                  body: "The first step to any lesson deciding what it is you want to teach! One lesson could 
                          change the world!!" 
                  },
                2: {
                   id: 2,
                   lessonId: 1
                   title: " Step 2 - Making your Lesson", 
                   body: "Once you've got your concept, next step is to log in, and click the "lesson
                         creator" tool and follow the steps!" 
                    },
                 3: {
                    id: 3,
                    lessonId: 1
                    title: " Step 3 - Find your Profile Pic" ,
                    body: "All lessons require some kind of picture, be sure to find one before you start!" 
                    }
                  },
        comments: {
                  1: { 
                     id: 1,
                     authorId: 2 ,
                     parentId: null,
                     lessonId: 1
                     comment_type: "comment"
                     body: "wow, what a great site, super helpful, wonder what I could build with this?",
                     createdAt: datetime,
                     updatedAt: datetime 
                        },
                    3: { 
                      id: 3
                      authorId: 4 ,
                      parentId: 1, 
                      lessonId: 1
                     comment_type: "comment"
                      body: "C'mon man, its ok, but really? Change the world? I think you need to check 
                             yourselves",
                      createdAt: datetime,
                      updatedAt: datetime
                       }
                    }
           users:{
                 1: {
                      id: 1,
                      username: "SocraTeach", 
                      lessonsWritten: [1,2],
                      commentsWritten: []   
                     },
                 2: {
                     id: 2,
                     username: "RepublicIndecency424", 
                     lessonsWritten: [3,4,5,7,8,9],
                     commentsWritten: [1,3,6,7,9,12]   
                    },
                3: {
                    id: 3, 
                    username: "XenophOWNED10000",
                    lessonsWritten: [6,10,11], 
                    commentsWritten: [2,4,5,8]   
                   },
               1742:{ 
                  id: 1742,
                 username: "KantEven"
                 lessonsWritten: [],
                 commentsWritten: []
                  }
                },
          ui: {
              modal: lesson_creation_tool, lesson_preview_page
              },
         errors: {
              login: ["Invalid username or password"],
             signup: ["That username already exists", "That email already is linked to an account", "Password must be 
                     greater than 6 characters],
     lessonCreation: ["Title cannot be blank", "Step title cannot be blank"],
           comments: ["comment cannot be blank "]
               },
            },
       session: {currentUserId: 1742}
        }
         

               
                 
                    
                      
                      
                      
                     