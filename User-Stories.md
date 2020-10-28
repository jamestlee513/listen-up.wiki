## Login

As a **web-page visiter**, I want to **be able to access my account**, so that I can **access my podcast playlists**.

### Questions
- Will the user enter a username or an email address to login?
  - User will login with email and password
- What would be the route for login?
  - User will login via `/login` route
- What happens if the username does not exist?
  - Display message `Username does not exist.`
- What happens if the username / password is incorrect?
  - Display a message `Username and/or password is incorrect.`
- Will the user be locked out if they have multiple incorrect password entries?
  - Not right now. May implement later
- Will they be able to reset their password if they forgot it?
  - Not right now. May implement later
- Where should the user be directed after login?
  - User will be directed to `\home`
- What kind of log in authentication will we use?
  - We will use token-based auth for now
- How long will the log in session last?
  - The session will last until the user logs out

### Acceptance Criteria
1 . Given that, I'm login page as a user 
 - When I'm on the /login route 
 - Then there will be a login form with an email and password field and a "login" button to submit the form
2. 


## Signup

As a **new user**, I want to **be able to sign up**, so that I can **access the website**.

### Questions

- Will the user enter a username and an email address to signup?
  - They will enter an email address and password to sign up
- Will we confirm the password during signup?
  - The user's password will be confirmed on signup
- What routes should we use for signup?
  - User will sign up via `/signup` route
- Will we confirm if it's a valid/unique email address?
  - The email address will be checked if it is valid and unique
- What happens if the user enters the wrong password confirmation?
  - An error message will display `Password and Confirm Password do not match.`
- Will there be any password requirements?
  - The password must be at least 8 characters (may add more requirements later)
- Will there be an age requirement?
  - The users must check off that they are at least 13 years old (may add a date selector later)
- Will they be logged in as soon as they sign up?
  - The user will be logged in as soon as they sign up
- Where will the user be directed after they successfully sign up?
  - User will be directed to `\home`

### Acceptance Criteria
1. TODO

## Demo User

As a **demo login**, I want to **be able to try the site out without signing up**.

### Questions

- Where will you be directed once you log in as a demo user?
- How will the demo user log in?
- What features will the demo users have?
- Will there be seed data for the demo user?
- Will there be tutorial bubbles for the demo user?
- How long will the demo session last for the demo user?

