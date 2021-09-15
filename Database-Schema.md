# Database Scheme

## Users

| Column Name    | Data Type     | Details               |
| -------------- | ------------- | --------------------- |
| id             | integer       | not null, primary key |
| email          | string        | not null, unique      |
| hashedPassword | string        | not null              |
| createdAt      | datetime      | not null              |
| updatedAt      | datetime      | not null              |

## Questions

| Column Name   | Data Type     | Details               |
| ------------- | ------------- | --------------------- |
| id            | integer       | not null, primary key |
| votes         | integer       | not null              |
| body          | text          | not null              |
| userId        | integer       | not null, foreign key |
| createdAt     | datetime      | not null              |
| updatedAt     | datetime      | not null              |

* userId references Users

## Answers

| Column Name   | Data Type     | Details               |
| ------------- | ------------- | --------------------- |
| id            | integer       | not null, primary key |
| votes         | integer       | not null              |
| body          | text          | not null              |
| userId        | integer       | not null, foreign key |
| questionId    | integer       | not null, foreign key |
| createdAt     | datetime      | not null              |
| updatedAt     | datetime      | not null              |

* userId references Users
* questionId references Questions