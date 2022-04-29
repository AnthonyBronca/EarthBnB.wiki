## API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

**Locations**

A logged-in user may view, post, delete, and update their listings dynamically on the page without causing a refresh/redirect.

* POST /api/locations
* DELETE /api/locations/:id
* PUT /api/locations/:id

**Bookings**

A logged-in user may view, post, edit, and delete their bookings dynamically on the page without causing a refresh/redirect.
* GET /api/bookings
* POST /api/bookings/:id
* PUT /api/bookings/:id
* DELETE /api/bookings/:id