This will be a living document.  The idea is to initially have a very minimal application.  Until M is able to spend more time on this, the application will be written in Python using Flask.

## Application structure

The application is broken into three tiers.  A web front end tier that renders html pages, a middleware tier with microservices defined by the API, and a data storage layer.

## Web site paths

- / if user is logged in, will redirect to /movielist.  Otherwise, will redirect to /login
- /logout will log out current user by destroying the user session and redirect to /
- /movielist will show the movie list of the logged in user.  If no user is logged in, will redirect to /

## API
### User
- /api/user/login.  POST will attempt to log in with the given credentials and return a user session token.  Initially, credentials are only a user name with alphabetic and numeric characters (no password)
- /api/user/create POST will create login if the name is not already taken.  Only users that are already logged in can create new users.  Creating a user consists of simply providing a valid user name (alphabetic and numeric characters) 
- /api/user/logout will invalidate the user session token for the current user.
### Movies
- /api/movies/list - will show a list of current user's movies.
- /api/movies/add - will add a movie to the given user's list.  Movie name can be string of any ASCII printable characters.

## Data storage
Users and movie lists are stored in a local file (users.ini, lists.ini) in the filesystem where the service code is.  This is temporary.
