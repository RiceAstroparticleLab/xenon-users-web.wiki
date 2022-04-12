All pages currently use `Bootstrap 3.4` -- bumping up the version would require more work because bootstrap has updated some of the classes used on this website. For documentation see their docs: https://getbootstrap.com/docs/3.4/components/.

The templating engine used for front end is `ejs`. EJS can be a bit finicky when you start learning to use it because of the syntax so keep https://ejs.co on hand for documentation and help.

For information on how express works see: https://expressjs.com/en/4x/api.html#express

Some important `req` elements used throughout the website:
* `req.user`: a copy of the user document from the `users` collection that is saved when a user is authenticated. This is used to ensure that a user has the correct permissions for certain buttons, pages or features. 

# Log In
## Views
The main appearance of the log in page is rendered using `/views/login.ejs`. However, in the event that the authentication fails, a banner is rendered using the `/views/wrong_pass.ejs`. 

## Routes
All the routes used for the login page are located in `/routes/auth`.
* `router.get('/login')`: renders the initial login page.
* `router.get('/logout')`: logs the user out by destroying the session and redirecting to the initial login page.

The following pages all use `wrong_pass.ejs` and render a wrong password message based off the message passed in as a variable:
* `router.get('/login_attempt_1vn9ub480ng49')`: email or password is incorrect 
* `router.get('/login_attempt_2cn9rbu94gi4n')`: GitHub ID is not in the database
* `router.get('/login_attempt_3poiux93jxm023')`: LNGS credentials are incorrect
* `router.get('/login_attempt_4sowc37fbw0fjy3f')`: LNGS credentials not in the database and therefore accounts must be linked

The following routes allow for authentication through Passport.js:
* `router.get('/github')`: Is called when the GitHub button is clicked to login
* `router.post('/ldap')`: Is called when the LDAP form in `LNGSmodal` is submitted with a username and password
* `router.post('/password')`: Is called when the email form in `localModal` is submitted with a username and password

The following route creates the callback link necessary to complete GitHub authentication. This should match the callback link in the ENV variables and in the OAuth App on GitHub.
* `router.get('/github/callback')`

## API
All API calls that are used in the login process can be found in `config/passport.js`. To authenticate with GitHub (https://www.passportjs.org/packages/passport-github2/), email (https://www.passportjs.org/packages/passport-local/) or LNGS (https://www.passportjs.org/packages/passport-ldapauth/), the `passport.use()` function is used.  
* **GitHub only**: In the event that a user is able to authenticate with their GitHub account, `@octokit/rest` (https://octokit.github.io/rest.js/v18/) is used in order to ensure that the user is both part of XENON1T and XENONnT GitHub organizations. 
* If the authentication is successful, `PopulateProfile()` is called in order to populate the profile for the authenticated user. This will allow for their information to be saved and used throughout the session.
* The MongoDB `users` collection is also queried to ensure that the email, GitHub or LNGS ID match with someone in our database. If not, their authentication fails.

Additional functions used in the login process:
* `logToFile()`: if an error occurs during the login process, this function logs the error to the specified file


# Profile
# Shifts
# Full Directory
## Views
The main appearance for the full directory is located in `views/fulldirectory`.
### Components
Some key components on this page are:
* `updateUserModal`: modal that contains a form `formUpdateUser` which allows users to be edited. When the form is submitted it makes a POST request to ____
* `newUserModal`: modal that contains a form `formAddUser` which allows users to be added. When the form is submitted it makes a POST request to `/shifts/users/adduser`

### JavaScripts
The following javascript functions are found in `/javascripts/text-validations.js`:
* ValidateForm()
* ValiDate()
* suggestRemoveForm()

The following javascript functions are found in `/javascripts/directory_scripts.js`:
* InitializeTable(
* InitializePrevTable(
* TechTable(
* PrevTechTable(

## Routes

# Forms
# Institutes