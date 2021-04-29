#### Terminology
- When spoken of a "hand", this could be replaced with a "roll". A hand/roll is the unique accumulated diceheads passed on by the server to each player. The "hand" terminology comes forth from the idea of a hand of cards. I used the word hadn because it felt more self explanatory then a roll. 
- When spoken of "currentBet" this means the bet from the lat player that performed the action "confirm call".

# Introduction

For this course one of the key focus points was the implementation of readme driven development. In this page I will take you into my mind while developing this app.

# Problems

Here is a list of concept / code related problems that I had to work out.

1. I need to create a "logic" file structure that points out easily how the app works.
2. I need to pass on turns in a logic way so every player has a turn before a player is selected for the second time.
3. I need to hand every player a unique hand withoud them knowing what the other players hand.
4. I need to update the UI on a pretty much constant basis as players should be unable to perform certain actions when its not their turn to perform these actions.
5. I need to create a "point of no return" in which every players is in a "ready to start" state and they "know" that they are entering the game with other players. ("point of no return" for a lack of a better term)
6. I need to implement functionality that acts when players disconnect. Lets say the player who has the turn exits the game. It shouldn't stall the game and the turn needs to be passed on.
7. I need to create some sort of a "game/referee" object that is updated on a concistant basis and (when logged) shows the correct state of the game.
8. I need to create functionality that makes players able to confirm certain choices during their turn. Confirming their "bluff" action and their "call" action should be handled properly and the server needs to update the "game/referee" object.
9. It turns out that sometimes a users socket disconnects while they are not actually leaving. This results in a very quick join withoud a page refresh. I need to handle this. The server should remember who that player was and update its socket (since reconnection to the servers socket leads to a new socket reference of the client. 
10. I need to add functionality that loads in another player as soon as he "joins" the game.
11. I need to add functionality that gives players the option to show their personally chosen display name. This needs to be send to the other clients as well.
12. I need to update the UI of all players whenever a player changes the currentBet by "confirming their call". The next player who has the turn should be unable to select a number of dice for their "call" thats lower than the number of dice of the currentBet.
13. Whenever a player who has the turn selects "confirm bluff" as their action this automatically ends the round. After this selection the server needs to assess whether the total number of diceheads of the dicehead thats in the currentBet (Number between 1-6) is higher or lower than the accumulated dice of that same dicehead in each players hand. Then the server will send this result to the client and the client will respond to the user with 1/3 states. These are: I won, I lost and someone else lost/won.
14. I need to create functionality that "creates" an array of dice of which the amount of entries corresponds to the number of dice each player should have in their hand (I chose 6 dice). These dice should be randomly selected.