Routes

# HTML
### GET / StaticPagesController#root


# API Endpoints
## users
### GET /api/users - returns the user information of history, upcoming reservations, points
### POST /api/users - sign up

## restaurants
### GET /api/restaurants - returns the restaurant information of description, location and reservations
### POST /api/restaurants - create a restaurant

## session
### POST /api/session - log in
### DELETE /api/session - log out

## reservations
### GET /api/reservations - returns relevant reservations
### GET /api/reservations/:id - returns reservation
### POST /api/reservations - creates a reservation
### DELETE /api/chirps/:id - remove a reservation


Frontend Routes
/ - splash page
/login
/signup
/users/:userId - user profile
/restaurants/:restaurantId - restaurant profile