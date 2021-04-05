## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints

## **`users`**
* `GET /api/users` - returns the user information of displayed posts/profile and for the User Search feature
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - edit profile

## **`session`**
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## **`posts`**
* `GET /api/posts` - returns relevant posts (filtered by data/params)
* `GET /api/posts/:id` - returns a post
* `POST /api/posts` - creates a post
* `PATCH /api/posts/:id` - edit a post
* `DELETE /api/posts/:id` - remove a post

## **`comments`**
* `POST /api/comments` - creates a comment
* `DELETE /api/comments/:id` - remove a comment

## **`friendship`**
* `GET /api/friends` - returns a list of friends
* `GET /api/friends/:id` - return a friend's profile page
* `DELETE /api/friends/:id` - remove a friend
