### General description

In database is used flyway migration approach.

### Entity relation diagram of batabase and workflow

![er-diagram](https://github.com/emotional-help-competition/backend/blob/main/docs/test_diagram.drawio.png)

### v1
question entity
* id int
* text nvarchar
* rate int

### v2
quiz entity
* id int
* name nvarchar
* description nvarchar
* created_at datetime

question entity
* id int
* text nvarchar
* emotion_id int

quiz_question entity (table many-to-many)
* quiz_id int
* question_id int

emotion entity
* id int
* description nvarchar


quiz_result entity
* id int
* user_id int
* created_at datetime


quiz_result_emotion entity (table many-to-many)
* quiz_result_id int
* emotion_id int
* value int


### v3
quiz entity
* id int
* name nvarchar
* description nvarchar
* created_at datetime

question entity
* id int
* text nvarchar
* emotion_id int

quiz_question entity (table many-to-many)
* quiz_id int
* question_id int

emotion entity
* id int
* description nvarchar

quiz_result entity
* id int
* quiz_id int
* user_id int
* emotion_id int
* score int
* created_at datetime

user entity
* id int  


