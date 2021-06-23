# user 
 
```

| column name   | data type | details               |
|  ------------ | ----------|-----------------------|
| id            | integer   | not null, primary key |
| email         | string    | not null, unique      |
| password      | string    | not null              |

```

# followers 
```

| column name   | data type | details               |
| ------------- | ----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null              |
| author_id     | integer   | not null              |
```
# comment claps 
```
| column name   | data type | details               |
| ------------- | ----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null              |
| comment_id     | integer   | not null             |
```
# stories 
```
| column name   | data type | details               |
| ------------- | ----------|-----------------------|
| id            | integer   | not null, primary key |
| title         | string    | not null              |
| content       | text      | not null              |
| user_id       | integer   | not null              |
| category_id   | integer   | not null              |
| content       | text      | not null              |
```

# stories claps 
```
| column name   | data type | details               |
| ------------- | ----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null              |
| story_id      | integer   | not null              |
```

# comments 
```
| column name   | data type | details               |
| ------------- | ----------|-----------------------|
| id            | integer   | not null, primary key |
| story_id      | integer   | not null              |
| user_id       | integer   | not null              |
```

# reading list 
```
| column name   | data type | details               |
| ------------- | ----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null              |
| story_id      | integer   | not null              |
```

# categories
```
| column name   | data type | details               |
| ------------- | ----------|-----------------------|
| id            | integer   | not null, primary key |
| name          | string   | not null               |
```
# story categories 

```
| column name   | data type | details               |
| ------------- | ----------|-----------------------|
| id            | integer   | not null, primary key |
| story_id      | integer   | not null              |
| category_id   | integer   | not null              |
```

| Column 1 Header | Column 2 Header | Column 3 Header |
| --------------- | --------------- | --------------- |
| Row 1 Column 1 | Row 1 Column 2 | Row 1 Column 3 |
| Row 2 Column 1 | Row 2 Column 2 | Row 2 Column 3 |
| Row 3 Column 1 | Row 3 Column 2 | Row 3 Column 3 |

 
