# REST = Representational State Transfer

### What is REST?

REST stands for Representational State Transfer.

It is an architectural style (not a protocol or framework) that defines principles and constraints for building scalable, maintainable, and interoperable web services.

👉 REST describes how systems communicate over HTTP in a standardized way.

### Breaking Down the Name

Representational: Resources are exchanged using representations (JSON, XML, etc.)

State: The client holds the application state; the server does not store client session state

Transfer: State is transferred between client and server through HTTP requests and responses

### Core REST Concepts

**Resources**

A resource is anything that can be identified by a URL.

Examples:
```bash
/users
/users/10
/orders/202
```

Resources are represented using formats like:

- JSON (most common)
- XML

**HTTP Methods**

REST uses HTTP verbs to define actions on resources:

Method | Action
-- | --
GET | Read
POST | Create
PUT | Update (replace)
PATCH | Partial update
DELETE | Remove

**Statelessness**

Each request must contain all information needed to process it.

- Server does not remember previous requests
- Authentication usually via tokens (JWT, OAuth)

**Representations**

The same resource can have different representations.

Example:
```bash
Accept: application/json
Accept: application/xml
```

### REST Constraints (Very Important)

REST is defined by 6 architectural constraints:

1. Client–Server

- Separation of concerns
- Client handles UI, server handles data

2. Stateless

- No server-side session
- Improves scalability

3. Cacheable

- Responses should define caching rules
- Improves performance

4. Uniform Interface

This is the most important constraint and includes:

- Resource identification via URLs
- Standard HTTP methods
- Self-descriptive messages
- Hypermedia (HATEOAS – optional in practice)

5. Layered System

- Client doesn’t know if it’s talking to the final server
- Enables proxies, gateways, load balancers

6. Code on Demand (optional)

- Server can send executable code (e.g., JavaScript)

### REST vs RESTful

- **REST** → Architectural style
- **RESTful API** → API that follows REST principles





