This will be a living document.  The idea is to initially have a very minimal application.  Until M is able to spend more time on this, the application will be written in Python using Flask.

## Application structure

The application is broken into three tiers.  A web front end tier that renders html pages, a middleware tier with microservices defined by the API, and a data storage layer.

## Web site paths

- / if user is logged in, will redirect to /movielist.  Otherwise, will redirect to /login
- /logout will log out current user by destroying the user session and redirect to /
- /movielist will show the movie list of the logged in user.  If no user is logged in, will redirect to /

## API
### User
- /user/login/{username}.  GET will attempt to log in with the given credentials and return a user session token that embeds the user JSON object.  Initially, credentials are only a user name with alphabetic and numeric characters (no password)
- /user/create POST will create login if the name is not already taken.  Input is JSON user document with name filled in.  Will return a JSON user object with user name and ID filled in.  Creating a user consists of providing a valid user name (alphabetic and numeric characters) 
### Movies
- /movies/list/{userID} - will show a list of a user's movies.
- /movies/add/{userID} - POST will add a movie to the given user's list.  Movie name can be string of any ASCII printable characters.

## Data storage
Users and movie lists are stored in a (TBD - maybe .ini file, maybe SQLite db, maybe redis, maybe MySQL)
