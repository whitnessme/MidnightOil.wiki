# Study Session Algorithm 

The outcome desired is that the selected confidence level of a card will increase or decrease the chance of the card showing up in the next study session.

I have decided to go with [A.J. Walker's Alias Method](https://en.wikipedia.org/wiki/Alias_method#:~:text=In%20computing%2C%20the%20alias%20method,arbitrary%20probability%20distribution%20pi.) to have weighted random selection. The set up is, at most, O(n) time but the selection is only O(1) time complexity each time. 



### Step 1: 
- User clicks ▶ button on a deck to start studying.
- This creates a study session

### Step 2: 
- Randomized array of 10 cards is fetched
- Shows first card, front side.

### Step 3:
- User flips the card to see the back of the card
- User self-assesses how well they knew the answer



## Possible Packages:
- [Python Vose Alias Method](https://github.com/asmith26/Vose-Alias-Method) *(using this one)
- [Node.js Walker Sample Package](https://github.com/mattbierner/walker-sample)