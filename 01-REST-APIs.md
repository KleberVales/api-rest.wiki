# 1. Definition of REST APIs

## 1.1 The practical definition (what does this mean in everyday life)?

# 2. Principles of REST architecture

## 2.1 Client-server decoupling
## 2.2 Stateless
## 2.3 Caching capability
## 2.4 Uniform interface
## 2.5 Layered system architecture
## 2.6 Code on demand (optional)

# 3. How a REST API works

# 4. REST API best practices

# 5. HTTP protocol

## 5.1 URL Structure
## 5.2 HTTP method

# 6. Advanced features

## 6.1 Authentication and authorization (JWT, OAuth2, Spring Security)

### 6.1.1 Authentication and Authorization
### 6.1.2 JWT (JSON Web Token)
### 6.1.3 OAuth 2.0

## 6.2 Pagination and filters in endpoints

## 6.3 API versioning (/v1/clients)

### 6.3.1 What Is API Versioning?
### 6.3.2 Why API Versioning Is Important
### 6.3.3 URL Versioning (Most Common)

## 6.4 HATEOAS (links within the answers)

### 6.4.1 Core Concept
### 6.4.2 Example
### 6.4.3 Benefits
### 6.4.4 Key Takeaway

---

|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---



# 1. Definition of REST APIs

A REST API (or RESTful API) is a communication interface between systems that follows a set of architectural principles called REST (Representational State Transfer).

This term was coined in 2000 by computer scientist Roy Fielding (one of the authors of the HTTP protocol) in his doctoral thesis. REST is neither a protocol nor a tool, but rather an architectural style for designing distributed systems, such as web APIs.

## 1.1 The practical definition (what does this mean in everyday life)?

A REST API is a set of rules and conventions that allow two systems (e.g., your app and a server) to exchange data over the internet in a standardized way, using the verbs and features of the HTTP protocol.

In practice, when you make a request to a REST API:

- You use URLs to identify resources (e.g., /users, /products/123).
- You use HTTP methods to specify what you want to do with these resources (GET to read, POST to create, PUT to update, DELETE to remove).
- You receive a response, usually in JSON or XML, containing the requested data or the result of the operation.

# 2. Principles of REST architecture

At its most basic level, an API is a mechanism that allows an application or service to access a resource present in another application, service, or database. The application or service accessing the resources is the client, and the application or service containing the resource is the server.

Some APIs, such as SOAP or XML-RPC, impose a rigid framework on developers. But developers can create REST APIs using virtually any programming language and various data formats. The only requirement is that they follow the six REST design principles.

## 2.1 Client-server decoupling

The interface (client) is separate from the data storage (server). They evolve independently.

## 2.2 Stateless

Each client request to the server must contain all the information necessary to be understood. The server does not retain "memory" of the client between requests.

## 2.3 Caching capability

When possible, resources should be cached on either the client or server side. Server responses should also contain information about whether caching is allowed for the delivered resource. The goal is to improve client-side performance while simultaneously increasing server-side scalability.

## 2.4 Uniform interface

Communication between client and server follows a fixed and standardized contract. It includes 4 sub-rules:

**a) Resource identification:** Each resource is identified by a unique URL (not by the action).\
**b) Manipulation via representations:** The client manipulates the resource through representations (JSON, XML), not the server's internal state.\
**c) Self-descriptive messages:** Each message (request/response) contains metadata that explains how to process it.\
**d) HATEOAS (Hypermedia as the Engine of Application State)** The server sends links in the response to indicate to the client what actions are possible to take next.

## 2.5 Layered system architecture

The client doesn't need to know if it's communicating directly with the server or with intermediaries (load balancers, caches, proxies).

## 2.6 Code on demand (optional)

REST APIs typically send static resources, but in certain cases, responses may also contain executable code (such as Java™ applets). In these cases, the code should only be executed on demand.

# 3. How a REST API works

REST APIs communicate via HTTP requests to perform standard database functions, such as creating, reading, updating, and deleting records (also known as CRUD) on a resource.

For example, a REST API would use a GET request to retrieve a record. A POST request creates a new record. A PUT request updates a record, and a DELETE request deletes one. All HTTP methods can be used in API calls. A well-designed REST API is similar to a website running in a web browser with built-in HTTP functionality.

The state of a resource at a given instant, or timestamp, is known as the resource representation. This information can be sent to the client in virtually any format, such as JSON (JavaScript Object Notation), HTML, XLT, Python, PHP, or plain text. JSON is popular because it can be read by both humans and machines and is language-neutral.

Request headers and parameters are also important in REST API calls, as they include important identifying information such as metadata, authorizations, Uniform Resource Identifiers (URIs), cache, cookies, and more. Request and response headers, along with conventional HTTP status codes, are used in well-designed REST APIs.

# 4. REST API best practices

While flexibility is a significant advantage of REST API design, this same flexibility also makes it easier to create a problematic or underperforming API. For this reason, professional developers share best practices in REST API specifications.

The OpenAPI Specification (OAS) defines an interface for describing an API in a way that any developer or application can discover and fully understand its parameters and features. This information includes available endpoints, operations allowed on each, operation parameters, authentication methods, and other details. The latest version, OAS3, includes handy tools like the OpenAPI Generator to generate API clients and server stubs in different programming languages.

Securing a REST API starts with adopting industry best practices. Use hashing algorithms to protect passwords and HTTPS to ensure secure data transmission. An authorization framework like OAuth 2.0 can help limit the privileges of third-party applications.

Using a timestamp in the HTTP header, an API can also reject all requests arriving after a certain period. Parameter validation and JSON Web Tokens are other ways to ensure that only authorized clients can access the API.

# 5. HTTP protocol

## 5.1 URL Structure

A URL (Uniform Resource Locator) is composed of parts that indicate the protocol, domain, and path to a specific resource. In your link, we have:

- https://www.example.com/test

1. https:// (Protocol)

This indicates that communication between your browser and the website will be secure, using SSL/TLS encryption.

It's the secure version of HTTP, protecting the exchanged data against interception.

2. www.example.com (Domain)

This is the website's unique address on the internet. It acts as an easy-to-remember "name" that points to the server where the website is hosted.

- www: This is a common, but standard, subdomain that usually points to the main version of the website.

- example: This is the chosen domain name (the brand or website name).

- .com: This is the domain extension (TLD - Top-Level Domain), originally used for commercial entities, but today it is the most popular and generic. 

3. /test (Path)

This is the part that specifies a specific resource within the server, such as a page, a file, or a directory. 
In your example, it points to a path called /test. However, the content of the page you submitted does not match this path.

## 5.2 HTTP method

# 6. Advanced features

## 6.1 Authentication and authorization (JWT, OAuth2, Spring Security)

### 6.1.1 Authentication and Authorization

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

### 6.1.2 JWT (JSON Web Token)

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

### 6.1.3 OAuth 2.0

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

## 6.2 Pagination and filters in endpoints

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

## 6.3 API versioning (/v1/clients)

### 6.3.1 What Is API Versioning?

API versioning is the practice of managing changes in an API without breaking existing clients.

As APIs evolve (new fields, new rules, removed behavior), versioning ensures:

- Old clients keep working
- New clients can use improved versions
- Changes are controlled and predictable

### 6.3.2 Why API Versioning Is Important

Without versioning:

- A breaking change can crash mobile apps or frontends
- Consumers are forced to update immediately
- Backward compatibility becomes unmanageable

With versioning:

- You evolve safely
- You support multiple clients
- You control deprecations

### 6.3.3 URL Versioning (Most Common)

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

## 6.4 HATEOAS (links within the answers)

HATEOAS (Hypermedia as the Engine of Application State) is a REST principle where API responses include links that guide the client on possible next actions, making APIs self-discoverable and reducing the need for hardcoded rules. In simple terms, the server tells the client what it can do next by embedding navigational links directly in the response.

### 6.4.1 Core Concept

- Definition: HATEOAS is a constraint of REST architecture introduced by Roy Fielding in 2000.
- Purpose: It allows clients to interact with APIs dynamically, without prior knowledge of all endpoints.
- Mechanism: Responses contain hypermedia links (like URLs) that describe valid next actions.

### 6.4.2 Example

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

### 6.4.3 Benefits

Self-documenting APIs: Clients discover available actions directly from responses.

Reduced coupling: Clients don’t need hardcoded knowledge of endpoints.

Flexibility: Servers can evolve without breaking clients.

Consistency: Similar to how web browsers navigate pages via links.

### 6.4.4 Key Takeaway

HATEOAS makes REST APIs more intuitive, scalable, and resilient by embedding navigational links in responses. It transforms APIs into systems that guide clients step by step, much like how websites guide users through hyperlinks.







