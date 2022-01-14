## Users

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | int | not null, primary key |
| fullName | string | not null |
| email | string | not null, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## HobbyPosts

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | int | not null, primary key |
| title | string | not null |
| content | string | not null |
| user_id | int| not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* userId references users table