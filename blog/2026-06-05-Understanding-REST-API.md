---
# REST API
---


# Understanding REST API's

Introduction

Imagine you're using a food delivery app.

You:

open the app,
search restaurants,
place an order,
track delivery.

How does the mobile app get all this information?

The answer is:

APIs (Application Programming Interfaces)

And one of the most common API styles is REST.

- Frontend → API → Backend

- REST is not a protocol, It is an architectural style for designing APIs.

Key Takeaways
REST is an architectural style.
REST APIs use HTTP.
Resources are represented using URLs.
HTTP methods define actions.
JSON is the most common data format.
REST APIs are stateless.
Proper status codes improve API design.
Almost every modern AI system relies on APIs.

## Cookies, Sessions, and JWTs

The Authentication Journey
    User
      ↓
      Login
      ↓
      Server verifies credentials
      ↓
      Identity established
      ↓
      Future requests identify user

The question is:

How do future requests identify the user?

There are three common approaches:

Cookies, 
Sessions, 
JWTs

-  What is a Cookie?

A cookie is:

A small piece of data stored in the browser.


- What is a Session?

A session is:

User state stored on the server.

- User -> Login => Server -> Create Session -> Store Session -> Set Cookie

Browser ->  Future Requests -> Cookie(sessionId)

Server -> Lookup Session -> Authenticate User

- What is JWT?

JWT stands for:

JSON Web Token

A JWT is:

A signed token containing user information.

Unlike sessions:

The server does NOT store user state.

The token itself contains the data.









