Database Diagram
===

Link to the DB Diagram : [dbdiagram.io](https://dbdiagram.io/d/5f8a914f3a78976d7b77ff46)

![DB Diagram image](https://i.imgur.com/LOEpnAS.png)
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
  quiz_type varchar // multiple choice, true/false 
  quiz_category varchar // animals, computer, etc.
}

Table questions
{
  id int [pk, increment]
  title varchar
  question_type unsigned // can be either true/false, multiple choice, ...
  
  Indexes {
    title
  }
}

// if the type of the question is a true false, we can add 2 answers
// with title either "true" or "false" and is_correct would be the right one
// if multiple choice, add 4

Table answers
{
  id int [pk, increment]
  question_id int
  title varchar
  boolean is_correct
}

Ref: answers.question_id > questions.id

Table quiz_questions
{
  quiz_id int
  question_id int
  
  Indexes {
    (question_id, quiz_id) [pk]
  }
}

// Foreign keys
// Many-to-one
Ref: quiz_questions.question_id > questions.id
Ref: quiz_questions.quiz_id > quizzes.id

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
  answer_id int
  
  answer_delay unsigned // in ms
  
  Indexes {
    (user_id, quiz_id, answer_id) [pk]
  }
}

// Foreign keys
// Many-to-one
Ref: user_answers.user_id > users.id
Ref: user_answers.quiz_id > quizzes.id
Ref: user_answers.answer_id > answers.id
```