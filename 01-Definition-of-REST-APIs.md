# 1. Definition of REST APIs

A REST API (or RESTful API) is a communication interface between systems that follows a set of architectural principles called REST (Representational State Transfer).

This term was coined in 2000 by computer scientist Roy Fielding (one of the authors of the HTTP protocol) in his doctoral thesis. REST is neither a protocol nor a tool, but rather an architectural style for designing distributed systems, such as web APIs.

## 1.1 The practical definition (what does this mean in everyday life)?

A REST API is a set of rules and conventions that allow two systems (e.g., your app and a server) to exchange data over the internet in a standardized way, using the verbs and features of the HTTP protocol.

In practice, when you make a request to a REST API:

- You use URLs to identify resources (e.g., /users, /products/123).
- You use HTTP methods to specify what you want to do with these resources (GET to read, POST to create, PUT to update, DELETE to remove).
- You receive a response, usually in JSON or XML, containing the requested data or the result of the operation.


