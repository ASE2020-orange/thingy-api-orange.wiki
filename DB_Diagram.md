Database Diagram
===

Link to the DB Diagram : [dbdiagram.io](https://dbdiagram.io/d/5f8a914f3a78976d7b77ff46)

![DB Diagram image](ThingyQuizDiagram.png)
```sql
Table users {
  id int [pk, increment] // auto-increment
  user_oauth_token varchar // TBD what to store exactly
  // for oauth we may need expiration date or something
}

Table quizzes
{
  id int [pk, increment]
  date datetime 
  difficulty unsigned // easy, medium, hard -> 0,1,2
  quizz_type varchar // multiple choice, true/false 
}

Table user_quizzes
{
  user_id int
  quiz_id int
  
  Indexes {
    (user_id, quiz_id) [pk]
  }
}

// Foreign keys
// Many-to-one
Ref: user_quizzes.user_id > users.id
Ref: user_quizzes.quiz_id > quizzes.id

Table user_answers
{
  user_id int
  quiz_id int
  
  answer_delay unsigned // in ms
  
  Indexes {
    (user_id, quiz_id) [pk]
  }
}

// Foreign keys
// Many-to-one
Ref: user_answers.user_id > users.id
Ref: user_answers.quiz_id > quizzes.id
```