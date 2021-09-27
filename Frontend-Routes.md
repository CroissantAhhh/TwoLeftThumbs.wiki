# Frontend Routes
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

### Login
- A user may use this form to submit login credentials to login and authenticate to the website. 

  - `GET  /users/login`

## Question Routes

- users can see a list of questions, see a specific question page. Logged in users may navigate to a form to post a new question
  - `GET  /questions`
  - `GET  /questions/add`
  - `GET  /questions/:questionId`

- logged in users can navigate to a form to edit their own questions
  - `GET  /questions/:questionId/edit`

- logged in users can navigate to a confirmation page to delete their own questions
  - `GET  /questions/:questionId/delete`

## Answers

- a logged in user can navigate to a form to edit an answer posted by them
  - `GET  /answers/:answerId/edit`

## Search
- a user can search for specific keywords and the questions matching the search are displayed

  - `GET /search/?queryString`


