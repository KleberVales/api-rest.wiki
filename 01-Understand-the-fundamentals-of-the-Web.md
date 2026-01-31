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

# Structure of a request: URL, headers, body, response

