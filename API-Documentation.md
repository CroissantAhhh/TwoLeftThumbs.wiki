# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Login
- A user may use this form to submit login credentials to login and authenticate to the website. 

  - `GET  /login`
  - `POST  /login`

## SignUp
- a new user can request a form and submit it to signup for a new account.

  - `GET  /signup` 
  - `POST  /signup`

## Home
- displays the 10 most popular questions asked

  - `GET  /`

## Questions
- a logged in user can ask or update a question, and delete their question

  - `GET  /questions/ask`
  - `POST  /questions`
  - `GET  /questions/:questionId/edit`
  - `PATCH  /questions/:questionId`
  - `DELETE  /questions/:questionId`

## Answers
- a logged in user can submit a new answer, and edit or delete their summited answer

  - `POST  /questions/:questionId/answers`
  - `PATCH  /answers/:answersId`
  - `DELETE  /answers/:answersId`

## Votes
- a logged in user and UpVote or DownVote a Question or Answer

  - `POST  /questions/:questionId/votes`
  - `POST  /answers/:answerId/votes`
  - `DELETE  /questions/:questionId/votes`
  - `DELETE  /answers/:answerId/votes`

## Search
- a user can search for specific keywords and the questions matching the search are displayed

  - `GET /search:queryString`


