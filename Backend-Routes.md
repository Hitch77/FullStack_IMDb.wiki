## HTML
* `GET/` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users`
* `POST /api/users`
### `session`
* `POST /api/session`
* `DELETE /api/session`
### `movies`
* `GET /api/movies`
### `reviews`
* `POST /api/movies/:movieId/reviews`
* `DELETE /api/reviews/:movieId`
### `likes`
* `POST /api/movies/:movieId/review`
* `DELETE /api/movies/:movieId/review/:likeId`
* `PATCH /api/movies/:movieId/review/:likeId`