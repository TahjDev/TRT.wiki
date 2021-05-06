# Backend Routes



##  HTML

* `Get /` `StaticPagesController#root`


##  API Endpoints

`##  users`
* 'GET /`  `/api/users/:id` - returns the users profile information ie: username and profile picture
* `POST /`  `/api/users` - signs up a user, and returns current user information
* `PATCH /` `/api/users/:id` - updates a users' username and profile picture
note: I don't need a route for watchlists because i'll send that information up with a user using `GET /api/users/:id`.
qWQW3R
`# sessions`
* `POST /`  `/api/sessions` - log a user in and return current user information
* `DELETE`  `/api/sessions - log out

`##  anime`
* `GET /` `/api/anime` - gets all anime
Note: I don't need a specific anime because that will be return with `GET /api/anime/episodes`
Note: I don't need the specific streaming service because I will send that up with * `GET /` `/api/anime` - gets all anime


`##  episodes`
* `GET /` `/api/anime/episodes` - gets all the episodes for a specific anime
* `GET /` `/api/episodes/:episode_id/comments` get all the comments for a specific episode
* `POST /` `/api/episodes/:episode_id/comments` - creates a comment

`##  genres `
* `GET /` `/api/genres` - returns all the anime for this specific genre



