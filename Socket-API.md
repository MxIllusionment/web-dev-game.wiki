The socket for a user will have its own API, defined in terms of events that are sent/received and the object data that is connected to those events. This will serve as a repository for this information for both front-end and back-end developers to reference.

When a socket is first opened, the server will expect the client to send a user information packet.
Event: ```user info```
Contents:  
```
{
  userId: user ID that Client is logged in as
}
```

***

When a chat message is sent on a socket, in either lobby or game room, the client sends the following:
Event: ```chat message```
Contents:
```
{
  message: text of message
}
```

When a chat message is sent on a socket, in either lobby or game room, the client sends the following:
Event: ```chat message```
Contents:
```
{
  message: text of message
}
```

When a chat message is broadcast to a room, the server sends the following:
Event: ```chat message```
Contents:
```
{
   username: username of sender
   message: text of message
   id: unique UUID of message for React keying
}
```

***

When a user's ID is accepted, the socket is left open, and the user is entered into the active user list, the server will send the following to all users in the 'lobby' room
Event: ```lobby info```
Contents:
```
{
   users: array of usernames for all users that are in the lobby and not in a game
}
```

***

When a player in the lobby challenges another player to a game, the client will send:
Event: ```challenge```
Contents:
```
{
   username: name of player to be challenged (target)
}
```

If a challenger wishes to withdraw a challenge, their client will send:
Event: ```withdraw challenge```
Contents: N/A

The server will then emit an event to the target:
Event: ```challenge```
Contents:
```
{
  username: username of challenger
}
```

The target's client will then sends an event based on that user's response:
Event: ```challenge response```
Contents:
```
{
  accepted: true/false
}
```

The challenger will receive an event from the server, whether it be due to challengee response or some error such as already having a pending challenge. NOTE: This may also be sent to the TARGET in the case where the challenger disconnects or withdraws the challenge.
Event: ```challenge response```
Contents:
```
{
  accepted: true/false
  message: message explaining "false" response
}
```

***

Once a challenge is accepted and a user moves forward, the server will send to both users:
Event: ```enter game```
Contents: 
```
{
  gameId: unique ID of game room
}
```

Once the client has loaded the game page, it will send to the server:
Event: ```player joined```
Contents: N/A

***

On the first turn, and when a turn is over, the server sends to both players:
Event: ```next turn```
Contents:
```
{
   currentPlayer: username of current player
   gameState: object with current game state
      {
         turn: # count of current turn
         gameOver: true/false if game has concluded
         winner: name of winning player
         playerStates: array of player game state
            {
               username: username of this player
               avatar: avatar string of this player
               score: final score (null except on game over)
               funding: # of funding points
               fep: # of front end points
               bep: # of back end points
               bugs: # of bugs
           }
      }
}
```

On the final turn, the server sends to both players:
Event: ```game over```
Contents:
```
{
   gameState: object with final state of the game, defined under 'next turn', above
}
```

When a player makes their choice for what to do with their turn, the client sends the information needed to process the turn:
Event: ```player turn```
Contents:
```
{
   choice: string with turn option player selected, from options of ['card', 'fund', 'frontend', 'backend', 'bugfix']
}
```
The server then forwards that information to the opponent:
Event: ```player turn```
```
{
   username
   turnInfo:  the contents of the player's turn information, as described above
}
```

If a player picks the 'card' option, the server sends the following to all players. It will be the client's responsibility to determine whether a player queries the DB for only the question text (current player) or the entire question (opponent)
Event: ```card info```
Contents:
```
{
   cardId: database ID of chosen card
   questionId: database ID of question to go with card
}
```

The current player will post their response in the game chat. The opponent's client will then send the following based on their assessment. This will be forwarded on to the current player, whose client may then query the question DB for the complete question so the answer can be displayed to them. 
Event: ```card response```
Contents:
```
{
   correct: true/false
}
```

The current player will be given time to read the answer to the question and yell at their opponent if they think they were judged incorrectly. When they're ready to move on, their client will send the following to tell the server to move to the next turn:
Event: ```card acknowledge```
Contents: N/A

After a card response is acknowledged by the current player, or if a player picks any of the other options, the server sends the following to all players, followed by the 'next turn' event
Event: ```turn result```
Contents:
```
{
   username: username of current player
   choice: choice the player made, as defined under "player turn" above
   success: OPTIONAL boolean displaying whether the player succeeded at a card challenge
   result: An object containing one or more of the following:
      {
         funding: +/- # of funding points
         fep: +/- # of frontend points
         bep: +/- # of backend points
         bugs: +/- # of bug points
      }

}
```

***

When a client wishes to leave a game room, the client will send:
Event: ```leave game```
Contents: N/A

If this occurs before the game is over, or if a player disconnects, the server will send to the remaining player:
Event: ```opponent left```
Contents: N/A