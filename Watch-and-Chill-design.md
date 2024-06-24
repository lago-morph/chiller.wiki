This will be a living document.  The idea is to initially have a very minimal application.  Until M is able to spend more time on this, the application will be written in Python using Flask.

## Application structure

The application is broken into three tiers.  A web front end tier that renders html pages, a middleware tier with microservices defined by the API, and a data storage layer.

Note that this is a "toy" application.  We allow anyone to create a user and don't have passwords.  Later we will add OAuth for authentication.

## Web site routes

- GET / redirects to GET /movielist
- GET /movielist will show the movie list of the logged in user.  If no user is logged in, will redirect to GET /user
- GET /user displays a form for the user name and login (POST /user/login) and create (POST /user/create) buttons.
- POST /user/login attempts to log in as the given user.  It is an error to try to log in as a user that does not exist, or with a username that is improperly formatted.  If the login is successful, set up the session information and redirect to / (which then redirects to the default place for logged in users).  If there is an error, GET /user with the error displayed.
- POST /user/create attempts to create the given user.  It is an error to try to create a user that already exists, or to use invalid formatting for the name.  If the create is successful, it will perform the authentication actions identical to POST /user/login, and will redirect to / (which will then redirect somewhere else).  If there is an error, GET /user with the error.
- GET /user/logout will log out the current user by destroying the user session and redirect to GET /user

## API
Note, there is overlap between the routes on the website and the API paths.  These are NOT the same thing.  The API will not be accessible from the outside, only from inside the application runtime environment.  
### User
- GET /user/login/{username}.  Will attempt to log in with the given credentials and return a user session token that embeds the user JSON object.  Initially, credentials are only a user name with alphabetic and numeric characters (no password)
- POST /user/create will create login if the name is not already taken.  Input is JSON user document with name filled in.  Will return a JSON user object with user name and ID filled in.  Creating a user consists of providing a valid user name (alphabetic and numeric characters) 
### Movies
- GET /movies/list/{userID} - will show a list of a user's movies.
- POST /movies/add/{userID} - POST will add a movie to the given user's list.  Movie name can be string of any ASCII printable characters.  Note that movie names do not need to be unique (there is no separate movie table in the data store)
### Diagram
```mermaid
%%{init: {"flowchart": {"htmlLabels": false}} }%%


flowchart LR
  classDef apiClass fill:#bfb
  classDef dbClass fill:#8df
  classDef userClass fill:#fcc
  classDef ingressClass fill:#ffa
  subgraph cluster
    direction LR
    ingress:::ingressClass ---> GET/movielist
    subgraph frontend
        direction TB
        GET/movielist
        POST/movielist/add
        GET/user
        GET/user/login
        POST/user/create
        GET/user/logout
    end
    subgraph api
        direction BT
        api-POST/movies/add/userID["`POST/movies/add/{userID}`"]:::apiClass
        api-GET/movies/list/userID["`GET/movies/list/{userID}`"]:::apiClass
        api-GET/user/login/username["`GET/user/login/{username}`"]:::apiClass
        api-POST/user/create[POST/user/create]:::apiClass
    end
    subgraph database
      db[(DB)]:::dbClass
    end
  end
  GET/movielist -.-> api-GET/movies/list/userID
  POST/movielist/add -.-> api-POST/movies/add/userID
  GET/user/login -.-> api-GET/user/login/username
  POST/user/create -.-> api-POST/user/create
  POST/user/create -.-> api-GET/user/login/username
  GET/user -- login ---> GET/user/login
  GET/user -- create ---> POST/user/create
  GET/user/login -- ok ---> GET/movielist
  GET/user/login -- failed ---> GET/user
  POST/user/create-- ok ---> GET/movielist
  POST/user/create-- failed ---> GET/user
  GET/user/logout ---> GET/user
  GET/movielist -- not logged in ---> GET/user
  GET/movielist ---> POST/movielist/add ---> GET/movielist

api-POST/movies/add/userID -.-> db 
        api-GET/movies/list/userID -.-> db
        api-GET/user/login/username -.-> db
        api-POST/user/create -.-> db



  user((user)):::userClass --> ingress
```

## Data storage
Users and movie lists are stored in a (TBD - maybe .ini file, maybe SQLite db, maybe redis, maybe MySQL)
