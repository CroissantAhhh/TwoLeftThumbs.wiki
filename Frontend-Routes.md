# User-facing routes

## /login
* Log in page
* This page displays a log in form

* GET /login
* POST /login

## /signup
* Sign up page
* This page displays a signup form.

* GET /signup
* POST /signup

## /
As a logged in user, this page displays the ten most highly upvoted questions, and the user will be able to navigate to any of them. There will be a navigation bar that allows the logged in user to view their profile, and to log out as well. As a logged out user, this page will describe what the website is about, and displays prominently links to the sign up and login pages. _Logged out users will also given the option to browse as a demo user._

* GET /

## /question/ask
This page displays a form with which a logged in user can ask a new question, as well as a navigation bar with login/signup or logout buttons.

* GET /question/ask
* POST /question/ask

## /question/:questionid

This page displays a question, can be viewed by logged in users or guests. The question will show its vote count, along with all of its answered to it, sorted by most upvoted. If you are the user who posted the question, you will be able to edit or delete your question. If you are any other logged in user, you will be able to post an answer to the question. If you posted an answer to the question, you will also be able to edit or delete it.

* POST /question/:questionId/votes
* DELETE /question/:questionId
* PUT /question/:questionId
* POST /question/:questionId/answer
* DELETE /answer/:answerId
* PUT /answer/:answerId

## /search/:searchQuery

This page displays the search results of whatever the user queried. The search results will be the top 10 most upvoted questions that are relevant to the search query. Both logged in and guest users will be able to search, view search results, and navigate to individual search results. 

* GET /question/:questionId

