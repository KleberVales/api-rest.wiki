# What is HTTP (web protocol)

HTTP stands for HyperText Transfer Protocol.
It is the core protocol of the web, used for communication between a client (usually a web browser) and a server.

In simple terms:\
👉 HTTP defines how requests and responses are sent over the internet.

When you open a website, HTTP is the “language” your browser uses to ask the server for data and receive it back.

### How HTTP Works (Client–Server Model)

HTTP follows a request–response model:

- Client (Browser) sends an HTTP request
- Server processes the request
- Server sends back an HTTP response

**Example:**

- You type https://example.com
- Browser sends an HTTP request to the server
- Server responds with HTML, CSS, JS, images, etc.
- Browser renders the page

### HTTP Request

An HTTP request contains:

**1. Request Method**

Defines what action the client wants to perform.

Common methods:

- GET → Retrieve data
- POST → Send data (create resource)
- PUT → Update a resource
- PATCH → Partially update
- DELETE → Remove a resource

Example:

```bash
GET /users HTTP/1.1
```

**2. URL (Endpoint)**

Specifies which resource is being accessed.

```bash
/users
```

**3. Headers**

Metadata about the request.

Examples:

- Content-Type
- Authorization
- Accept
- User-Agent

Example:
```bash
Content-Type: application/json
```

**4. Body (Optional)**

Used mainly with POST/PUT/PATCH to send data.

Example:
```json
{
  "name": "John",
  "email": "john@email.com"
}
```

### HTTP Response

The server sends back a response with:

**1. Status Code**

Tells the result of the request.

Common Status Codes

- 200 OK → Success
- 201 Created → Resource created
- 204 No Content → Success, no body
- 400 Bad Request → Client error
- 401 Unauthorized → Not authenticated
- 403 Forbidden → Not allowed
- 404 Not Found → Resource doesn’t exist
- 500 Internal Server Error → Server failure

**2. Headers**

Metadata about the response.

Example:
```pgsql
Content-Type: application/json
```

**3. Body**

The actual content returned (HTML, JSON, etc.).

Example:
```json
{
  "id": 1,
  "name": "John"
}
```

### Stateless Protocol

HTTP is stateless 🚫
- That means:

   - Each request is independent
   - The server does not remember previous requests

- To maintain state, we use:

   - Cookies
   - Sessions
   - Tokens (JWT, OAuth)

### HTTP vs HTTPS

HTTP | HTTPS
-- | --
Not secure | Secure
Data in plain text | Data encrypted
Port 80 | Port 443
Vulnerable to attacks | Uses SSL/TLS

### HTTP Versions

- HTTP/1.1 → Most common, text-based
- HTTP/2 → Faster, binary, multiplexing
- HTTP/3 → Uses QUIC (UDP), even faster & lower latency

# Main methods: GET, POST, PUT, DELETE, PATCH

HTTP methods (also called verbs) define what action the client wants to perform on a resource identified by a URL.

### 1. GET — Retrieve data

Purpose: Read or fetch data from the server.

- Key points

   - Does not change server state
   - Idempotent (multiple calls → same result)
   - No request body (by convention)
   - Can be cached

Example
```bash
GET /users/1
```

**Typical responses**

- 200 OK
- 404 Not Found

### 2. POST — Create data

Purpose: Create a new resource or submit data for processing.

- Key points
   - Not idempotent
   - Sends data in the request body
   - Each request may create a new resource

Example
```bash
POST /users
```

```json
{
  "name": "John",
  "email": "john@email.com"
}
```

**Typical responses**

- 201 Created
- 400 Bad Request

### 3. PUT — Update (replace) a resource

Purpose: Update or replace an entire resource.

- Key points
   - Idempotent
   - Replaces the full resource representation
   - Missing fields may be overwritten or removed

Example
```bash
PUT /users/1
```

```json
{
  "name": "John Doe",
  "email": "john.doe@email.com"
}
```

**Typical responses**

- 200 OK
- 204 No Content
- 404 Not Found

### 4. PATCH — Partial update

Purpose: Update part of a resource.

- Key points

   - Updates only specified fields
   - More efficient than PUT for small changes
   - Idempotency depends on implementation

Example
```bash
PATCH /users/1
```

```json
{
  "email": "new@email.com"
}
```

**Typical responses**

- 200 OK
- 204 No Content

### 5. DELETE — Remove a resource

Purpose: Delete a resource from the server.

- Key points

   - Idempotent
   - Removes the resource permanently (or logically, depending on system)

Example
```bash
DELETE /users/1
```

**Typical responses**

- 200 OK
- 204 No Content
- 404 Not Found


# Status codes (200 OK, 404 Not Found, 500 Internal Server Error)

### What are HTTP Status Codes?

HTTP status codes are 3-digit numbers sent by the server in an HTTP response to tell the client what happened with the request.

They answer one simple question:\
👉 “Did the request work? If not, why?”

### Status Code Categories

Status codes are grouped by their first digit:

Range | Category | Meaning
-- | -- | --
1xx | Informational | Request received, still processing
2xx | Success | Request was successful
3xx | Redirection | Client must take additional action
4xx | Client Error | Problem with the request
5xx | Server Error | Problem on the server

### 200 OK — Success

**Meaning**

The request was successfully processed.

- When it’s used

   - Successful GET
   - Successful PUT / PATCH
   - Successful DELETE (sometimes)

### 404 Not Found — Client Error

**Meaning**

The server could not find the requested resource.

- When it’s used

   - Resource does not exist
   - Incorrect URL
   - Resource was deleted

### 500 Internal Server Error — Server Error

**Meaning**

The server encountered an unexpected condition and failed to process the request.

- When it’s used

   - Unhandled exceptions
   - Null pointer / runtime errors
   - Database connection failures

# Structure of a request: URL, headers, body, response

### Structure of an HTTP Request & Response

- HTTP communication happens in two parts:

   - Request → sent by the client
   - Response → sent by the server

### URL (Request Target)

The URL identifies where the request is sent and which resource is being accessed.

**URL Structure**
```bash
https://api.example.com:443/users/10?active=true
```

Part | Meaning
-- | --
https | Protocol
api.example.com | Domain
443 | Port (optional)
/users/10 | Path (resource)
?active=true | Query parameters

- Purpose

   - Defines the resource
   - Should use nouns, not verbs
   - Works together with the HTTP method

### Headers (Metadata)

Headers are key–value pairs that provide additional information about the request or response.

- Common Request Headers

   - Content-Type → Format of request body
   - Accept → Expected response format
   - Authorization → Credentials or token
   - User-Agent → Client info

Example:
```less
Content-Type: application/json
Authorization: Bearer eyJhbGci...
```

### Body (Optional Data)

The body carries the actual data sent to the server.

- Key points

   - Used mainly with POST, PUT, PATCH
   - Format defined by Content-Type
   - Can be JSON, XML, form-data, etc.

Example (JSON body)
```json
{
  "name": "Maria",
  "email": "maria@email.com"
}
```

### HTTP Response

The response is what the server sends back after processing the request.

It contains status code, headers, and body.

**a) Status Code**

Indicates the result of the request.

Examples:

- 200 OK
- 201 Created
- 404 Not Found
- 500 Internal Server Error

**b) Response Headers**

Metadata about the response.

- Common examples:

   - Content-Type
   - Cache-Control
   - Set-Cookie

Example:
```pgsql
Content-Type: application/json
```

**c) Response Body**

The actual content returned by the server.

Example:
```json
{
  "id": 10,
  "name": "Maria",
  "email": "maria@email.com"
}
```






