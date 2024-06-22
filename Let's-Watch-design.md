This will be a living document.  The idea is to initially have a very minimal application.  Until M is able to spend more time on this, the application will be written in Python using Flask.

- / if user is logged in, will take them to /movies/list.  Otherwise, will GET on /user/login
- /user/login.  GET will show login form, even if user is already logged in.  POST will attempt to log in with the given credentials.  If successful, will redirect to /.  If unsuccessful, will GET /user/login, with message.  Credentials are a string with alphabetic and numeric characters (no password)
- /user/create GET will show user create page.  POST will create login, then redirect back to /user/create with message showing status of create command.  Only users that are already logged in can create new users.  Creating a user consists of simply providing a valid user name (alphabetic and numeric characters) 
- /user/logout will invalidate current session and redirect to /
- /movies/list - will show a list of current user's movies.  If no user is logged in will redirect to /
- /movies/add - will add a movie to the current user's list.  If no user is logged in will redirect to /.  Movie name can be string of any ASCII printable characters.

Users and movie lists are stored in a local file (users.ini, lists.ini) in the filesystem where the service code is.  This is temporary.
