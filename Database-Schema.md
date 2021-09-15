# Database Scheme

## Users

| Column Name   | Data Type     | Details               |
| ------------- | ------------- | --------------------- |
| id            | integer       | not null, primary key |

## Questions

| Column Name   | Data Type     | Details               |
| ------------- | ------------- | --------------------- |
| id            | integer       | not null, primary key |
| userId        | integer       | not null, foreign key |

## Answers

| Column Name   | Data Type     | Details               |
| ------------- | ------------- | --------------------- |
| id            | integer       | not null, primary key |
| userId        | integer       | not null, foreign key |
| questionId    | integer       | not null, foreign key |