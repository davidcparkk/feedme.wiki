# Backend Routes

## HTML
* `GET / StaticPagesController#root`

## API Endpoints

### `users`
* GET /api/users - returns the user information of top unread content, available feeds, and 'Add Content Feature'
* POST /api/users - sign up

### `session`
* POST /api/session - log in
* DELETE /api/session - log out

### `feeds`
* GET /api/feeds - returns all user feeds
* GET /api/feeds/:id - returns feed
* POST /api/feeds- creates a feed
* PATCH /api/feeds/:id - edit a feed
* DELETE /api/feeds/:id - remove a feed

### `source`
* GET /api/sources - returns all sources
* GET /api/sources/:id - returns source

### `article`
* GET /api/sources/:source_id/articles - returns all articles
* GET /api/sources/:source_id/articles/:article_id - returns relevant article

### `reads`
* POST GET /api/sources/:source_id/articles/:article_id/reads - mark as read
* DELETE /api/sources/:source_id/articles/:article_id/reads - mark as unread