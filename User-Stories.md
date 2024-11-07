# User Stories

### Sign Up
- As a user, I want to be able to sign up for the website with a "Sign Up" button
  - When first loading the website, the user will be shown a modal overlay prompting them to sign up (or log in)
  - After filling out and submitting the form with a username, email, and password, the user will be taken to the landing page where they can view the tutorial board

### Log In
- As a user, I want to be able to log in to my existing account with a "Log In" button
  - When first loading the website, the user will be shown a modal overlay prompting them to log in (or sign up)
  - After filling out and submitting the form with an email and password, the user will be taken to the landing page where they can see their boards

### Demo User
- As a user, I want to be able to demo the site without needing to log in or create an account
  - On the login/sign up modal, the user will be shown an extra button to "Log in as Demo User"
  - After clicking the button, the user will be taken to the landing page where they can see a list of pre-created boards for demoing the different features of the site

### View Boards
- As a user, I want to be able to see all of the boards which contain my notes
  - After logging in, the user will be shown a landing page with their current "root" board
  - On the same page, the user will be presented with a toolbar with a "File" button
  - Clicking the "File" button will present the user with a dropdown menu with a "Boards" option
  - After clicking the "Boards" option, users will be presented a modal where they can select from their boards
  - Selecting a board in this modal will take the user back to the landing page and show them the newly selected board

### Create a Board
- As a user, I want to be able to create new boards
  - In the "Boards" modal (accessed via the File > Boards dropdown menu option), the user will be shown a "+" button
  - After clicking the "+" button, a new board will be added to the list

### Rename a Board
- As a user, I want to be able to change the titles of my boards
  - At the bottom of the landing page for a board, the user will be presented with the board's title
  - When hovering over the title of the board, the title's background will change and the cursor will be changed to a pointer
  - After clicking on the title, the user will enter a text field where they can edit the board's title
  - When the text field loses focus, any changes made to the title will be saved to the database

### Delete a Board
- As a user, I want to be able to delete my boards
  - In the "Boards" modal, the user will be shown a "Toggle Delete" button
  - After clicking the "Toggle Delete" button, the user will be presented with a trash can icon on each of the boards in the list
  - Clicking any of the trash can icons will delete the board it is associated with, removing it from the list