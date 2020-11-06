## Login

As a **web-page visiter**, I want to **be able to access my account**, so that I can **access my podcast playlists**.

### Questions
- Will the user enter a username or an email address to log in?
  - User will login with an email and password
- What would be the route for login?
  - User will log in via the `/login` route
- What happens if the username does not exist?
  - Display the message `Username does not exist.`
- What happens if the username/password is incorrect?
  - Display a message `Username and/or password is incorrect.`
- Will the user be locked out if they have multiple incorrect password entries?
  - Not right now. May implement later
- Will they be able to reset their password if they forgot it?
  - Not right now. May implement later
- Where should the user be directed after login?
  - User will be directed to `\home`
- What kind of login authentication will we use?
  - We will use token-based auth for now
- How long will the login session last?
  - The session will last until the user logs out

### Acceptance Criteria
1. **Given** that I am on the home page
    - **When** I click to login 
      - **Then** I will be redirected to the login route
2. **Given** that I am at the login page
    - **When** I enter my login info 
      - **Then** I will be redirected to the /home page
3. **Given** that I enter a username that doesn't exist
    - **When** I continue to the password
      - **Then** a message will display that it does not exist
4. **Given** that I am an existing user
    - **When** I enter an incorrect password
      - **Then** a message display saying an incorrect password was entered 
    - **When** I Log-in with my credentials
      - **Then** I will be redirected to the "/home"
    - **When** I'm the user home page
      - **Then** the session will last until the user logs out

## Signup

As a **new user**, I want to **be able to sign up**, so that I can **access the website**.

### Questions

- Will the user enter a username and an email address to signup?
  - They will enter an email address and password to sign up
- Will we confirm the password during signup?
  - The user's password will be confirmed on signup
- What routes should we use for signup?
  - User will sign up via the `/signup` route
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
  - User will be directed to `/home`

### Acceptance Criteria
1. **Given** that, I'm on the login page as an existing user 
   - **When** I'm on the /login route 
     - **Then** there will be a login form with an email and password field and a "login" button to submit the form
2. **Given** that, I'm on the login page as a new user
    - **When** I'm on the login page 
      - **Then** there will be a button that takes me to the "/signup" route
3. **Given** that I'm on the signup page 
    - **When** the form loads up
      - **Then** there will be fields to insert email, password, and confirm password. 
4. **Given** that the user signup is an email for username
    - **When** I sign up with an email
      - **Then** it will check for it to be a valid email and to be unique.
5. **Given** that I'm able to enter a password for new user
    - **When** I insert my password and confirm the password
      - **Then** it will check if meets pw requirements and check that it matches the confirm password
6. **Given** that I'm signing up 
    - **When** I select to create user
      - **Then** a message confirmation will display to confirm that I am at least 13 years old.
7. **Given** that I meet all requirements
    - **When** I submit my information 
      - **Then** it will redirect me to the "/home"
      
## Demo User

As a **demo login**, I want to **be able to try the site out without signing up**.

### Questions

- Where will you be directed once you log in as a demo user?
  - The user will be directed to `/home`
- How will the demo user log in?
  - The user will log in by clicking the `Demo Login` button on the `/login` page
- What features will the demo users have?
  - The demo user has an example profile has pre-seeded playlist data and all other normal user features
- Will there be tutorial bubbles for the demo user?
  - Not right now. May implement later
- How long will the demo session last for the demo user?
  - The session will last until the user logs out

### Acceptance Criteria
1. **Given** that I am a user without an account on the home page
    - **When** I'm on the /login route 
      - **Then** there will be a button with the display of 'demo login' that I can click to use more features of the app
2. **Given** that I choose to log in as a demo user
    - **When** I log in as demo I will directed to the /home route
      - **Then** I will see a seed data
3. **Given** that I am logged in as a demo user 
    - **When** I navigate to a podcast
      - **Then** I will be able to view all podcasts
    - **When** I select a playlist from the podcast page
      - **Then** that podcast will be added to the demo accounts corresponding playlist
    - **When** I select a star rating on a selected podcast
      - That rating will display as the demo user's rating for the podcast
4. **Given** that I am logged in as a demo user and I want to edit playlists
    - **When** I select a playlist
      - **Then** I will be able to edit the podcasts on the playlist
    - **When** I select the podcast list
      - **Then** I will be able to add and name new playlists
      - **Then** I will be able to rename or delete any custom playlists
5. **Given** that I want to log out as the demo user
    - **When** I click the log-out button I will be redirected to the '/login' route
      - **Then** I will not be able to access app features reserved for users



## Podcasts

As a **logged in user** I want to **see the selected podcast's image, overview, reading status, comments, and ratings**

### Questions

- What does a single podcast display to a user?
  - The user will be able to see the selected podcast's image, overview, reading status, comments, and ratings
- Will the user be able to add the selected podcast to a podcast playlist from the page?
  - Yes, the user will be able to select from a dropdown which playlist to add the podcast to
- Will there be links to different podcast outlets?
  - The user will have podcast links (apple, spotify, etc) available to redirect to
- Will the user be able to preview the selected podcast?
  - Not right now. May implement later

### Acceptance Criteria
1. **Given** that I want to view a single podcast
    - **When** I select it 
      - **Then** it will display the podcast's image, overview, reading status, comments, and ratings
    - **When** I view the podcast 
      - **Then** If I like the podcast I will be able to select the status and add to a playlist
    - **When** I'm viewing the information 
      - **Then** if I want to listen to it I will be able to see the platforms where I can listen to it. 

## Playlists

As a **logged in user** I want to be able to **view my podcast playlists**

### Questions
- Will you be able to see all your playlists?
  - Yes, the user will be able to see all their playlists on a sidebar
- In each playlist, how will the podcasts show up?
  - The user will be able to see the podcasts in a stack
- What details will show up in each playlist?
  - For each specific podcast in the playlist, the user will be able to see the podcast picture, name, host(s), average rating, user rating, date listened, date added
- Will you be able to create your own personal playlists?
  - Yes, the user will be able to create their own playlists
- How will the user enter in the information for a new playlist they are creating?
  - The user will enter the name of the playlist which will show up in their sidebar
- Will the user be able to delete custom playlists?
  - Yes, the user will be able to delete their own playlists
- Will the user be able to rename their custom playlists?
  - Yes, the user will be able to rename their own playlists
- Will they be able to sort their playlists (by rating, by title)?
  - We will implement this feature if time permits
- Will the user be able to remove a podcast from their playlist?
  - Yes, there will be a delete button next to the podcast in the playlist

### Acceptance Criteria
1. **Given** that I am a logged-in user and
    - **When** I'm on the `/home` route
      - **Then** there will be a sidebar that allows me to view all my playlists in a column
      - **Then** the playlists on the sidebar will have a delete option for custom playlists on hover over each playlist
      - **Then** an option to add a new custom playlist will appear on the sidebar
      - **Then** an option to rename a custom playlist will appear on hover over each playlist
    - **When** the delete option for a custom playlist is clicked
      - **Then** a delete action will be sent to the database and the playlist will be removed from the sidebar
    - **When** I click the rename option for a playlist
      - **Then** a text box will appear to rename the playlist
      - **Then** the changes will update into the database and will be reflected in the sidebar
    - **When** I select to add a new custom playlist
      - **Then** a text box will appear so that I can input the name of the playlist
      - **Then** the playlist will posted into the database and appear in the sidebar
    - **When** I select a playlist on the sidebar 
      - **Then** my playlist information and podcasts will populate a list I can scroll through
      - **Then** the podcasts in my playlist will display the podcast picture, name, host(s), average user rating, user rating, date listened, and date added information
    - **When** I have a playlist selected and is displaying the containing podcasts
      - **Then** the option to delete podcasts should appear for each podcast
    - **When** I click the delete option on a podcast in my selected playlist
      - **Then** That podcast should be removed from the playlist
2. **Given** that I am an unauthenticated user
    - **When** I try to access my playlists
      - **Then** I will be redirected to the login page

## Reviews

As a **logged in user** I want to be able to **write reviews with ratings and post them to each podcast that I view**.

### Questions

- How will the reviews be displayed to the user?
  - They will be displayed at the bottom of the podcast's page
- How long can the review be?
  - The reviews will be at max 5000 words and 20 words minimum
- Will other users be able to like and comment specific reviews?
  - Not right now. May implement later
- How will ratings be displayed?
  - They will be displayed as filled in stars out of 5 along with a numeric average
- Where will users be able to rate and review podcasts?
  - For now, only on the individual podcast page
- Will you be able to delete or edit your review?
  - Yes, users will be able to delete and edit their reviews in the reviews section of the podcast
- Will users be able to update their ratings of the podcast?
  - Yes, on the rating feature of the podcasts, users are able to reselect a rating out of 5 stars

### Acceptance Criteria
1. **Given** that I'm a logged-in user and
    - **When** I'm on the /podcasts/id route
       - **Then** there will be a section under the podcast details showcasing all the reviews
2. **Given** that I'm a logged-in user and
   - **When** I'm on the /podcasts/id route
     - **Then** I will be able to go down to the review section and fill out a form to submit my own review
   - **When** I try to fill out the form with over 5000 words and try to click the "submit" button
     - **Then** at the top of the form I will receive an error message stating that I have gone over the character limit
   - **When** I try to fill out the form with under 20 words and try to click the "submit" button
     - **Then** at the top of the form I will receive an error message stating that I have have not provided enough characters to submit my review.
3. **Given** that I'm a logged-in user and
    - **When** I'm on the /podcasts/id route
      - **Then** I will be able to go down to the review section and edit my reviews
    - **When** I'm at the reviews section and I click on the "edit" button
      - **Then** I will be able to make changes to my review and click a "submit" button to make my changes
    - **When** I'm at the reviews section and I click on the "delete" button
      - **Then** I will be able to delete my review from the website
4. **Given** that I'm a logged-in user and
   - **When** I'm on the /podcasts/id route 
      - **Then** I will be able to submit a rating for the selected podcast under the podcast details
   - **When** I'm at the above the review section and I click on the click the select element button
      - **Then** I will be able to submit my rating

## Listen Status

As a **logged-in user** I want to be able to **change the status of the podcast** which will **update my default playlists ('will listen' playlist, 'have listened' playlist, and 'currently listening' playlist)**

### Questions

- What options will the user have under the dropdown for 'Listen Status'?
  - The user will be able to select 'listened to', 'currently listening', 'want to listen to', and add to other playlists
- Will the listen status be displayed on the podcast page after it has been selected?
  - Yes, individual podcasts will display the current playlist that they currently belong to in the drop down
- Will the playlists show updated podcasts after their status has been changed?
  - Yes, playlists will be automatically updated with new podcasts
- Will the added podcasts reflect when they were added to each playlist?
  - Yes, the time stamp will be added when the podcast is added to the playlist

### Acceptance Criteria
1. **Given** that I'm a logged-in user and
   - **When** I'm on the /podcasts/id route
     - **Then** there will be a drop down menu where I will be able to set a listening status for the selected podcast
   - **When** I select an option from the drop down menu
     - **Then** I will see the changes reflected on the default playlist and/or custom playlist
   - **When** I select an option from the drop down menu
     - **Then** I will see the changes reflected on the actual podcast details section
2. **Given** that I'm a logged-in user and
   - **When** I'm on the /playlists/id route
     - **Then** I will see the date the podcast was added to my playlist

