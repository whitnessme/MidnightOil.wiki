### 1. Landing (no user) _"/"_ `<Landing />`
* `<NavBar />`
    * Logo
    * About info?
    * Log In & Get Started buttons

### 2. Dashboard Page (logged in) _"/dashboard"_ `<Dashboard />`
* `<NavBar />`
    * Logo
    * small User photo
    * Logout button
* `<UserBar />`
    * Large User photo
    * User's name
    * Stats
* `<DecksList />`
    * Labels for table: (DECKS | + Create)
    * `<DeckPreview />` (map)
        * Deck name, number of cards
        * Play button _(coming soon)_
        * "Add Cards" button
        * "..." button ; has Edit and Delete buttons
            * `<EditDeckModal />`
* + Button | Create new Deck
    * `<CreateDeckModal />`

### 3. Deck Page _"/decks/deck_id"_ `<DeckPage />`
* `<NavBar />`
* `<DeckHeader />`
    * "<-- Back to Decks" button on bar of its own
    * Icon, Deck name, About
    * _Mastery percentage (coming soon)_
    * _Study button (coming soon)_
    * `<CardsButtons />`
        * Preview Cards | _has `<CardsListTab />` show_
        * Edit Cards | _has `<CreateCardsFormTab />` show_
        * _Browse Deck (coming soon)_
* `<CardsListTab />`
    * `<CardPreview />` (map)
        * Rectangle:
            * Left side: Front
            * Right side: Back
        * Pencil icon to edit the card
            * `<EditCardModal />`
        * Set confidence level: (edit rating)
            * column of 1-5 colored boxes
* `<CreateCardsTab />`
    * `<LeftCardsCol />`
        * `<MiniCards />` (map)
            * front / back (selected card has blue border)
            * + Create New Card
    * `<CreateCardForm />`
        * Above the cards: "Discard Changes" | "Save"
        * Front card
        * Back card
