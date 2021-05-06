I think the user login behavior can be based on the https://github.com/alperg/reactreadinglist-auth example from Alper. This provides four routes for the API:

* /auth/user - GET
Send: N/A (credentials sent via cookie)
Receive:
```
{
  username
  email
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

Question API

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

CARD API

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
