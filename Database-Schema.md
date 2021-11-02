# Database Scheme

## Users

| Column Name       | Data Type     | Details               |
| --------------    | ------------- | --------------------- |
| id                | integer       | not null, primary key |
| username          | string        | not null, unique      |
| email             | string        | not null, unique      |
| hashedPassword    | string        | not null              |
| profile_photo_url | string        |                       |
| createdAt         | datetime      | not null              |
| updatedAt         | datetime      | not null              |

## Questions

| Column Name   | Data Type     | Details               |
| ------------- | ------------- | --------------------- |
| id            | integer       | not null, primary key |
| title         | string        | not null              |
| body          | text          | not null              |
| userId        | integer       | not null, foreign key |
| createdAt     | datetime      | not null              |
| updatedAt     | datetime      | not null              |

* userId references Users

## Answers

| Column Name   | Data Type     | Details               |
| ------------- | ------------- | --------------------- |
| id            | integer       | not null, primary key |
| body          | text          | not null              |
| userId        | integer       | not null, foreign key |
| questionId    | integer       | not null, foreign key |
| createdAt     | datetime      | not null              |
| updatedAt     | datetime      | not null              |

* userId references Users
* questionId references Questions

## Votes

| Column Name   | Data Type     | Details               |
| ------------- | ------------- | --------------------- |
| id            | integer       | not null, primary key |
| dir           | integer       | not null, (-1, 0, 1)  |
| answerId      | integer       | foreign key           |
| userId        | integer       | not null, foreign key |
| questionId    | integer       | foreign key           |
| createdAt     | datetime      | not null              |
| updatedAt     | datetime      | not null              |

* userId references Users
* questionId references Questions
* answerId references Answers