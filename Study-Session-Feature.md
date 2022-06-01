# Study Session Feature

> The outcome desired is that the selected confidence level of a card will increase or decrease the chance of the card showing up in the next study session.

I have decided to go with [A.J. Walker's Alias Method](https://en.wikipedia.org/wiki/Alias_method#:~:text=In%20computing%2C%20the%20alias%20method,arbitrary%20probability%20distribution%20pi.) to have weighted random selection. The set up is, at most, O(n) time but the selection is only O(1) time complexity each time. 


## Very Basic Flow of the Studying: 
#### Step 1: 
- User clicks ▶ button on a deck to start studying.
- This creates a study session

#### Step 2: 
- Randomized array of 10 cards is fetched
- Shows first card, front side.

#### Step 3:
- User flips the card to see the back of the card
- User self-assesses how well they knew the answer


***

## Possible Packages:
- [Python Vose Alias Method](https://github.com/asmith26/Vose-Alias-Method) *(using this one)
- [Node.js Walker Sample Package](https://github.com/mattbierner/walker-sample)

***

## Saving "Game" State:
> Pros and cons of saving the study session state in different ways & the whys.

_Situations that I'm considering:_ 
1. If a user refreshes in the middle of a study session?
2. If a user navigates out of the study session without finishing?
3. If a user goes through all 10 cards and its completed?
4. _(if using localStorage)_ If a user deletes their cache/cookies? 
5. If a user edits the localStorage data? (card ids, counts?)


***

## Database Save State Version:
#### Step 1:
- User initiates a study session (a couple of places to click to start studying)
- CREATE _study session_ model instance (include the 10 random cards in initialization)
#### Step 2:
- Card shows up, front-facing
    - Key into study session to pick out card
    - `curr_rating` will determine the border-bottom & button color (grey if the card hasn't been "seen" yet)
- User click "Reveal Answer" button
#### Step 3:
- Card flips, back-facing now
- User clicks 1-5 confidence rating
    - PUT _card_ to update the `curr_rating` row.
    - PUT _study session_ to update the specific confidence rating counter
#### Step 4:
- Card is removed from the queue/array if confidence is self-assessed as a 2-5 rating.
    - Card isn't removed for getting a 1 rating & will show up again at the end (like Anki)
#### Step 5:
- Repeat **Steps 2-5** until queue/array is empty.
#### Step 6:
- Checkpoint page appears to show the statistics of the session
    - The percentages of each confidence rating
    - Show proficiency level (confidence levels are certain "points") 

**Pros:**
 1. Saves all data, could be used for a chart on their improvement over time
 2. All handled in the same way, through the database

**Cons:**
 1. Lots of instances of study sessions created & lots of data
 2. What about the edge cases?
    - Would have to be saving the updated array each time with whether or not they'll answered it because on refresh any array would disappear. 
    - Could save only array of cards in local storage? Or update context? 
 3. Lots of fetching and api calls to both cards & study sessions, could slow things down.
4. For refreshes, I would need to hold onto the study session id somehow...


***

## Study Session in Local Storage Version
#### Step 1:
- User initiates a study session
- Local storage object is emptied / Reset cards array to empty & counters to 0.
- API fetch to study_cards_routes to get 10 random cards & puts them in the empty cards array in local storage
#### Step 2:
- Card shows up, front-facing
    - Key into study session --> cards array to pick out cardId
    - API fetch to get ONE card (then if they edit card to fix typo or add then the state change can update the card's face automatically) 
    - `curr_rating` will determine the border-bottom & button color (grey if the card hasn't been "seen" yet)
- User click "Reveal Answer" button
#### Step 3:
- Card flips, back-facing now
- User clicks 1-5 confidence rating
    - PUT _card_ to update the `curr_rating` row.
    - update local storage object for the chosen rating counter
#### Step 4:
- Card is removed from the queue/array if confidence is self-assessed as a 2-5 rating.
    - Card isn't removed for getting a 1 rating & will show up again at the end (like Anki)
#### Step 5:
- Repeat **Steps 2-5** until queue/array is empty.
#### Step 6:
- Checkpoint page appears to show the statistics of the session (pulled from the local storage) 
    - The percentages of each confidence rating
    - Show proficiency level (confidence levels are certain "points") 

**Pros:**
1. Saves a lot of space and time from not having to update through the backend to the database
2. Will be persisted if refreshed but traveling away from the study page will still allow a new session to start because the Study buttons will wipe the local storage object. 

**Cons:**
1. No data saved on previous study sessions (would need a solution for this if I wanted to implement a progress chart feature) 
2. Lots of moving parts for different things--but doable!

***

_Basically what needs to be saved, either as a database table OR a local storage object:_
| key | type  |
|--|--|
|deck_id  | integer |
|cards | array of 10 random cards |
| one_count | integer |
| two_count | integer |
| three_count | integer |
| four_count | integer |
| five_count | integer |


