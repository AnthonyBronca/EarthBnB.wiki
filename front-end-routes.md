## Home Page
This page displays prompts to sign in, sign up, and gives a bit of information about the website.

* GET '/'

**/**

## Nav Bar
This bar will show up at the top of the layout for most pages. Users can click links in the nav bar to login, demo login, register, view users, and ask questions

* GET /users

* GET /users/login

* GET /users/signup

* GET /locations

* GET /users/logout

## Login Page
This page displays a log-in form for users to access their profiles.

* GET /users/login
* POST /users/login

## Logout Page
This page confirms users logging out of the session.

* POST /users/logout

## Registration Page
This page displays a registration form to sign up as a user.

* GET /users/login
* POST /users/signup



# API routes

## Bookings

A logged-in user may delete and create their bookings dynamically on the page without causing a refresh/redirect.

* GET /api/bookings
* PUT /api/bookings/:id
* POST /api/bookings
* DELETE /api/bookings/:id

## Locations

A logged-in user may view, post, delete, and update their locations dynamically on the page without causing a refresh/redirect.

* GET /api/locations
* POST /api/votes
* DELETE /api/votes/:id
* PUT /api/votes/:id
