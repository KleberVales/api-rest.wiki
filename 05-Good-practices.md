# Structure URLs clearly (/clients/{id}/orders)

# Use the correct status codes

# Return standardized error messages

# Document the API using Swagger/OpenAPI

### What Is Swagger / OpenAPI?

OpenAPI is a specification that describes how an API works:

- Endpoints
- HTTP methods
- Request/response formats
- Status codes
- Authentication
- Error messages

Swagger is a set of tools built around the OpenAPI specification.

👉 In short:\
**OpenAPI = the standard**\
**Swagger = the tools that implement it**

### Why Document an API?

API documentation allows developers to:

- Understand available endpoints
- Know how to send requests correctly
- See request/response examples
- Test APIs without writing code
- Onboard new developers faster

### What Swagger Documentation Includes

A well-documented API describes:

- Endpoint paths (/users)
- HTTP methods (GET, POST, PUT, DELETE)
- Parameters (path, query, headers)
- Request body structure
- Response models
- Status codes
- Error formats
- Authentication (JWT, OAuth2, API Key)

### Example: Swagger UI

Swagger usually provides a web interface where you can:

- Browse all endpoints
- Expand an endpoint to see details
- Try requests directly in the browser
- See live responses

👉 It acts as interactive documentation.

### How Swagger Works in Practice

1. You define your API using OpenAPI annotations or YAML/JSON

2. Swagger generates:

    - Documentation
    - Interactive UI
    - Client SDKs (optional)

### Common Ways to Use Swagger

- Code-first (most common)

    - Documentation generated from code annotations
    - Popular in Spring Boot

- Design-first

    - Write OpenAPI spec first
    - Generate server or client code from it


