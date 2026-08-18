# 1. Authentication and authorization (JWT, OAuth2, Spring Security)

## 1.1 Authentication and Authorization
## 1.2 JWT (JSON Web Token)
## 1.3 OAuth 2.0

# 2. Pagination and filters in endpoints

# 3. API versioning (/v1/clients)

## 3.1 What Is API Versioning?

## 3.1 What Is API Versioning?
## 3.2 Why API Versioning Is Important
## 3.3 URL Versioning (Most Common)

# 4. HATEOAS (links within the answers)

## 4.1 Core Concept
## 4.2 Example
## 4.3 Benefits
## 4.4 Key Takeaway


---

||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---

# 1. Authentication and authorization (JWT, OAuth2, Spring Security)

## 1.1 Authentication and Authorization

**Authentication ❓**

Who are you?\
It verifies the identity of a user or system.

**Authorization 🔐**

What are you allowed to do?\
It defines permissions after the user is authenticated.

👉 Authentication comes first, authorization comes after.


**Authentication Example**

- User logs in with email + password
- System verifies credentials
- System confirms identity

✅ User is authenticated

**Authorization Example**

- Authenticated user tries to:
    - Access /admin
    - Delete a resource
- System checks roles/permissions

✅ Allowed or ❌ denied

## 1.2 JWT (JSON Web Token)

What is JWT?

JWT is a token-based authentication mechanism.

After login, the server issues a signed token that the client sends with every request.

**JWT Flow**

- User logs in (username + password)
- Server validates credentials
- Server generates a JWT
- Client stores the token
- Client sends token in every request:
```makefile
Authorization: Bearer <token>
```
- Server validates the token and authorizes the request

**JWT Structure**

A JWT has three parts:
```css
Header.Payload.Signature
```

- Header → Algorithm & type
- Payload → User data (claims)
- Signature → Prevents tampering

⚠️ JWT is signed, not encrypted (by default).

**Why JWT Is Popular**

- Stateless
- Scales well
- Perfect for REST APIs & microservices
- No server-side session storage

## 1.3 OAuth 2.0

What is OAuth2?

OAuth 2.0 is an authorization framework, not an authentication protocol.

It allows applications to:

- Access resources
- On behalf of a user
- Without sharing credentials

**OAuth2 Real-World Example**

“Login with Google”

- You authenticate with Google
- Google authorizes access
- App receives an access token
- App uses token to access protected resources

# 2. Pagination and filters in endpoints

When an API returns large amounts of data, pagination and filters help:

- Improve performance
- Reduce response size
- Make data easier to consume
- Avoid overloading the server and client

**Pagination**

What is Pagination?

Pagination means returning data in small chunks (pages) instead of all records at once.

Instead of returning 10,000 items, the API returns:

- Page 1 → 20 items
- Page 2 → 20 items
- etc.

**Filters**

What Are Filters?

Filters allow the client to narrow down results based on criteria.

They are usually passed as query parameters.

Example Filters
```pgsql
GET /users?status=ACTIVE&role=ADMIN
```

This returns only:

- Active users
- With admin role

# 3. API versioning (/v1/clients)

## 3.1 What Is API Versioning?

API versioning is the practice of managing changes in an API without breaking existing clients.

As APIs evolve (new fields, new rules, removed behavior), versioning ensures:

- Old clients keep working
- New clients can use improved versions
- Changes are controlled and predictable

## 3.2 Why API Versioning Is Important

Without versioning:

- A breaking change can crash mobile apps or frontends
- Consumers are forced to update immediately
- Backward compatibility becomes unmanageable

With versioning:

- You evolve safely
- You support multiple clients
- You control deprecations

## 3.3 URL Versioning (Most Common)

Example
```bash
/v1/clients
/v2/clients
```
**How It Works**

- Version is part of the URL
- Each version represents a contract
- Breaking changes go into a new version

**Pros**

- Very clear and explicit
- Easy to understand and test
- Widely used in REST APIs

**Cons**

- URL changes between versions
- Code duplication if not managed well

# 4. HATEOAS (links within the answers)

HATEOAS (Hypermedia as the Engine of Application State) is a REST principle where API responses include links that guide the client on possible next actions, making APIs self-discoverable and reducing the need for hardcoded rules. In simple terms, the server tells the client what it can do next by embedding navigational links directly in the response.

## 4.1 Core Concept

- Definition: HATEOAS is a constraint of REST architecture introduced by Roy Fielding in 2000.
- Purpose: It allows clients to interact with APIs dynamically, without prior knowledge of all endpoints.
- Mechanism: Responses contain hypermedia links (like URLs) that describe valid next actions.

## 4.2 Example

Imagine an API for managing users:

Without HATEOAS
```json
{
  "id": 1,
  "name": "Alice"
}
```

The client must already know which endpoint to call for updates or deletion.

With HATEOAS
```json
{
  "id": 1,
  "name": "Alice",
  "_links": {
    "self": { "href": "/users/1" },
    "update": { "href": "/users/1/update" },
    "delete": { "href": "/users/1/delete" }
  }
}
```

## 4.3 Benefits

Self-documenting APIs: Clients discover available actions directly from responses.

Reduced coupling: Clients don’t need hardcoded knowledge of endpoints.

Flexibility: Servers can evolve without breaking clients.

Consistency: Similar to how web browsers navigate pages via links.

## 4.4 Key Takeaway

HATEOAS makes REST APIs more intuitive, scalable, and resilient by embedding navigational links in responses. It transforms APIs into systems that guide clients step by step, much like how websites guide users through hyperlinks.


