# Users

## Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the /signup page:
        * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the sign-up form. Not only do I want to be automatically logged in, but I also want to be directed to the same page I was on prior to going to the sign up page.
    * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.

## Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the /login page:
        * I would like to be able to enter my username and password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the lob-up form. Not only do I want to be automatically logged in, but I also want to be directed to the same page I was on prior to going to the sign up page.
    * When I enter invalid data on the log-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.

## Staying Logged In

* I want to be able to stay logged in, if I check the appropriate option for it. I certainly hope that I do not need to re-login every time I access the site, as it is a mainstream feature for sites these days.

## Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the /signup or /login pages:
        * I can click on a Demo User button to log me in and allow me access as a normal user.
            * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site:
        * I can log out of my account and be redirected to either whatever page I was already on, or just the home page if I was on a user-specific-only page.


# Creating, Viewing, Editing, Deleting Questions

## Asking a Questions

* As a logged in user, I want to be able to ask a new question about anything gaming related.
    * I can write and submit my new question.
        * So hopefully someone could chime in and answer my question

* As a logged in user, I want to be able to ask a new question/keywords about anything gaming related.
    * I can write and submit my new question/keywords
        * In return, I'm expecting a list of relevant questions, answers as well as comments based upon my search terms along with their vote counts; ordered by rating.

## Viewing Questions
* As a logged in/ logged out user, I want to be able to view a selection of the most recent queries people have as.
    * When I’m on the /home page:
        * I can view the ten most recently posted questions.
            * So that I can read, interact, and learn something new about a game, which I hadn’t previously known

* As a logged in or logged out user, I want to be able to view a specific question and its associated answers/comments as well as upvotes/downvotes.
    * When I'm on the /questions/:id page:
        * I can view the questions, as well as the associated answers/comments and downvotes/upvotes.
            * So that I can read and respond to answers/comments I think are/not helpful

## Updating Questions and Answers
*  As a logged in user, I want to be able to edit my questions by clicking an ‘Edit’ button associated with the question anywhere that question appears.
    * When I'm on the /questions, /questions/:id, or /users/:id/questions pages:
        * I can click "Edit" to make permanent changes to questions I have posted.
            * So that I can fix any errors I make in my questions.

* As a logged in user, I want to be able to edit my answers by clicking an 'Edit' button  associated with the answer anywhere that answer appears. 
    * When I'm on the /questions, /questions/:id or /user/:id/questions pages:
        * I can click "Edit to make permanent changes to answers I have posted.
            * So I can update any errors I made in the answers I've given.

* As a logged in user, I want to be able change my vote by clicking on the vote button associated with the answer/question anywhere that answer/question appears.
    * When I'm on the /questions, /questions/:id or /user/:id/questions pages:
        * I can click the upvote/downvote button to make permanent changes to votes I have casted.

## Deleting Questions
* As a logged in user, I want to be able to delete my question by clicking a Delete button associated with the question anywhere that questions appears.
    * When I'm on the /questions, /questions/:id, or /users/:id/questions pages:
        * I can click "Delete" to permanently delete a question I have posted.
            * So that when I realize I shouldn't have publicly said something, I can easily remove it.

