# User-facing routes

## /

This page displays twenty most recent hobbyPost Titles along with posted date and hobbyist name, as well as a navigation bar with login/signup or logout buttons.

* GET /

## /login

This page displays a login form with email and password.

* GET /login
* POST /login

## /signup

This page displays a sign up form with full name, email, and password.

* GET /signup
* POST /signup

## /hobbyPost/:id

This page displays a hobby post. Each hobbyPost has an edit and delete button if it belongs to the currently logged in user. Logged in users can shaka the hobbyPost on this page. Logged in users can also follow the hobbyist displayed on the page.

* GET /hobbyPost/:id
* POST /hobbyPost/:id/shakas
* DELETE /hobbyPost/:id/shakas
* POST /hobbyPost/:id/follow
* DELETE /hobbyPost/:id/follow
