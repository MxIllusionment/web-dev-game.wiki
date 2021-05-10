## AUTH API
I think the user login behavior can be based on the https://github.com/alperg/reactreadinglist-auth example from Alper. This provides four routes for the API:

* /auth/user - GET  
Send: N/A (credentials sent via cookie)  
Receive:
```
{
  username
  email
  avatar
  _id
}
```
OR null if not logged in

* /auth/login - POST  
Send: 
```
{
  username
  password
}
```
Receive:
```
{
  username
  email
  avatar
  _id
}
```

* /auth/logout - POST  
Send: N/A (credentials sent via cookie)  
Receive:
```
{
  msg: outcome
}
```

* /auth/signup - POST  
Send: 
```
{
  username
  email
  password
}
```
Receive:
```
{
  error: error on failure
}
OR
{
  username
  email
}
```

***

## Question API

/api/question/:id - GET  
Send: N/A  
Receive:
 ```
string with text of question
```

/api/question/complete/:id - GET  
Send: N/A  
Receive:
 ```
{
  _id
  category: "frontend" or "backend"
  subcategory: OPTIONAL string i.e. "react", "html", etc.
  text: string with the text that is shown to the player
  answer: string with the text that is shown to the opponent that provides the answer
}
```

***

## CARD API

Client requests the details of a specific card by ID  
* /api/cards/:id - GET  
Send: N/A  
Receive:
```
{
  _id
  category: "frontend" or "backend"
  subcategory: OPTIONAL string i.e. "react", "html", etc.
  title: string with the card's header
  text: string with the text that is shown to the player
  success: an "effect" object, described below, that occurs if the player succeeds at the card challenge
  failure: an "effect" object, described below, that occurs if the player fails the card challenge
}
```

Effect object:  
```
{
  _id
  funding: numerical effect on funding, can be positive or negative
  fep: numerical effect on front end points, can be positive or negative
  bep: numerical effect on back end points, can be positive or negative
  bugs: numerical effect on bug points, can be positive or negative
  special: OPTIONAL string that described more complex things a card might do (primarily here for future use)
}
```

***

## GAMEDATA API

Client requests the details of the Game History by the user ID  
* /api/users/gamehistory/:id - GET  
Send: N/A  
Receive: Array of game history data
```
{
  _id
  result(String): win, loss, or tie. The result of the game.
  frontEndCorrect(Number): Amount of correctly answered front-end questions in a single game.
  frontEndTotal(Number): Total of answered front-end questions in a single game.
  backEndCorrect(Number): Amount of correctly answered back-end questions in a single game.
  backEndTotal(Number): Total of answered back-end questions in a single game.
  timestamp(Date Object): A timestamp of when the game was played
}
```
* /api/users/gamehistory/:id - POST  
Send: 
```
{
  _id
  result(String): win, loss, or tie. The result of the game.
  frontEndCorrect(Number): Amount of correctly answered front-end questions in a single game.
  frontEndTotal(Number): Total of answered front-end questions in a single game.
  backEndCorrect(Number): Amount of correctly answered back-end questions in a single game.
  backEndTotal(Number): Total of answered back-end questions in a single game.
  timestamp(Date Object): A timestamp of when the game was played
}
```
Receive: N/A

***

## User Avatar API

Client requests the avatar string that's saved for their avatar. Using req.body.avatar

* /api/users/avatar/:id - POST  
Send: 
```
{
  avatar(String): id of the avatar.
}
```
Receive: N/A

