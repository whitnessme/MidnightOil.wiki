## Users
  ### Sign Up
  * As an unregistered user, I want to be able to sign up for the website via a sign-up form, so I can use the site's functionality.
      - [ ] A link/button is in the navigation bar, "Get Started", when not already signed in
      - [ ] When clicking the link/button a modal appears with Sign Up form.
      - [ ] After filling out the form and clicking a Submit button an account is created. 
      - [ ] If the form has errors upon submission, the errors are displayed back to the user and the form is re-rendered with fields filled with the user's previous input
      - [ ] The user is redirected to the dashboard page for the account.
      - [ ] The navigation bar now displays a 'log out' button so the user knows they are logged in.
 ### Log In
  * As an unauthorized user, I want to be able to sign into my account, so that I can access the site's functionality specific to my account
       - [ ] A link/button appears in the navigation for Log In when not already signed in
       - [ ] When clicking the link/button a modal appears with log in form requiring email and password.
       - [ ] After filling out the sign-in form with email and password and clicking a login button the user is logged in
       - [ ] If the user mistypes their log in or log in information doesn't match the database of users, a error message will be rendered and the login form will be re-rendered
       - [ ] The user is redirected to their account's dashboard page
       - [ ] The navigation bar now displays a 'log out' button so the user knows they are logged in
 ### Demo User
  * As an unregistered user and unauthorized user, I would like to be able to sign in as a demo user, so that I can explore the site's functionality without signing up
       - [ ] A demo user login button is clearly visible sign-in modal.

## Decks
_As a logged-in user:_
* **C:** I would like to create a deck for a specific subject so I can add cards to it.
     - [ ] A create button is visible on a bar below navigation and a user bar, on dashboard page. 
* **R:** I want to see all my decks and my progress (_coming soon with study feature_) on each deck so I can determine what I need to study.
    - [ ] The user's decks are displayed in a list on the dashboard page.
    - [ ] A chevron right icon, when hovered will tell the user it can view the deck, once clicked it takes the user to the deck's page to see the cards within this deck
     - [ ] On the deck's page, a user can see the description of the deck on the Deck Details tab
* **U:** I would like to edit a deck to change its name or description if I make a mistake or think of a better name
    - [ ] There is an ellipsis icon on the right of every deck, when hovered over, shows a pencil icon the user can click to bring up an Edit Deck modal form with the info displayed.
     - [ ] On the deck's page, a user can edit the description of the deck on the Deck Details tab by clicking the pencil icon on the top right of the About element. 
* **D:** I want to delete a deck that I no longer use and don't want to see anymore
    - [ ] There is an ellipsis icon on the right of every deck, when hovered over, shows a trash-can icon the user can click to delete the deck.

## Cards
* **C:** I want to create a new card for my deck so I can have more material to study
    - [ ] On the deck's page, on the Edit Card tab, there is a plus button on the cards column that will open a new card and with a blank front and back card displayed where the user can type on.
    - [ ] There is a save button on the top right of the cards, if the user has not typed in either the front and/or back, it will give an error above that the user must type in both fields. 
* **R:** I want to see the contents of each card in a deck so I can see what I will be studying.
    - [ ] On the deck's page, on the Preview Cards tab, a user can see and scroll through all the cards that have been added to the deck.
    - [ ] On the Edit cards tab, the user can see a list of the cards as well, but tinier displays. 
* **U:** I want to edit individual cards for when I need to add something or I accidentally typed something wrong
    - [ ] On both the Preview cards tab and Edit Cards tab a user can edit an individual card.
    - [ ] On the Preview Cards tab: a user can click the pencil icon to open an Edit Card modal to edit the front, back, and set the confidence level from 1-5. Setting this will change the border-bottom of the cards on the preview cards tab. So a user can easily see which one's they need to study vs the ones they can probably skip more often.
    - [ ] On the Edit Cards tab: the window is already focused on the front of the first card, with the typing indication already flashing to indicate a user can type there to edit the card. Clicking on the back card will change the focus to the back. The Save icon changes from Save to Saved once clicked and no errors are displayed.
* **D:** I want to delete a card that I no longer need.
    - [ ] On the Preview cards tab, there is a trash-can icon to the right of every card that a user can click to delete that particular card.

_In progress:_
## Study Session
_As a logged-in user:_
* C: I want to start a study session round on a deck so I can go through each card, studying.
* C: After a round I want to be able to start another study session to keep studying.
* R: I want to see each card's front and tell myself what I think the answer is.
* R: I want to see my progress bar update on each card so I can tell how much longer I have in each round.
* R: After the round is done I want to see the results and how far my mastery of the whole deck is.
* U: I want to mark a rating for how well I knew each card so I can accurately master each card.

## Sharing Decks
* As a logged-in user: 
    * R: I want to be able to browse decks that other users have created. 
    * C: I want to be able to add other's decks to my account so I can study them without having to create my own.
    * C/U: I want to be chose whether or not I want others to see my decks.
* As a not logged-in user:
   * R: I want to be able to browse the decks others have shared so I can decide if I want to sign-up. 


