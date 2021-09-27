# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Homepage Routes

- the about page, this page is the default homepage for logged out users, logged in users may also navigate to this page
  - `GET  /` (for logged out users)
  - `GET  /about` (for logged in users)

- the team page, that shows the creators of the website
  - `GET  /team`


## User Routes

### SignUp
- a new user can request a form and submit it to signup for a new account.

  - `GET  /users/register` 
  - `POST  /users`

### Login
- A user may use this form to submit login credentials to login and authenticate to the website. 

  - `GET  /users/login`
  - `POST  /users/login`

### Logout
- a logged in user may click the logout button to log out
  - `POST /users/register` 

## Question Routes

- users can see a list of questions, see a specific question page. Logged in users may post a new question with a form
  - `GET  /questions`
  - `GET  /questions/add`
  - `POST  /questions`
  - `GET  /questions/:questionId`

- logged in users can edit questions posted by themselves
  - `GET  /questions/:questionId/edit`
  - `PUT  /questions/:questionId`

- logged in users can delete questions posted by themselves
  - `GET  /questions/:questionId/delete`
  - `DELETE  /questions/:questionId`

## Answers
- a logged in user can add answers to a specific question page

  - `POST  /answers`

- a logged in user can edit an answer posted by them
  - `GET  /answers/:answerId/edit`
  - `PUT  /answers/:answerId`

- a logged in user can delete an answer posted by them
  - `DELETE  /questions/:questionId`

## Answers
- a logged in user can submit a new answer, and edit or delete their summited answer

  - `POST  /questions/:questionId/answers`
  - `PATCH  /answers/:answersId`
  - `DELETE  /answers/:answersId`

## Votes
- a logged in user can upvote and downvote questions and answers

  - `POST  /votes/:answerId`
  - `POST  /votes/questions/:questionId`

## Search
- a user can search for specific keywords and the questions matching the search are displayed

  - `GET /search/?queryString`


