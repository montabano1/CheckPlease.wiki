```
# Routes

**# HTML**
### GET / StaticPagesController#root


_API endpoints_
##** USERS**
### GET /api/users - returns the user information of history, upcoming reservations, points
### POST /api/users - sign up

## **RESTAURANTS**
### GET /api/restaurants - returns the restaurant information of description, location and reservations
### POST /api/restaurants - create a restaurant

## **AVAILABILITIES**
### GET /api/restaurants/:restaurant_id/availabilities - returns availabilities of a specific restaurant
### POST /api/restaurants/:restaurant_id/availabilities - creates an availability

## **SESSION**
### POST /api/session - log in
### DELETE /api/session - log out

## **RESERVATIONS**
### GET /api/reservations/:id - returns a reservation
### POST /api/reservations - creates a reservation
### DELETE /api/chirps/:id - remove a reservation

## **RATINGS**
### POST /api/restaurants/:restaurant_id/ratings
### POST /api/restaurants/:restaurant_id/ratings/:id


## **FRONTEND ROUTES**
/ - splash page
/login
/signup
/users/:userId - user profile
/restaurants/:restaurantId - restaurant profile