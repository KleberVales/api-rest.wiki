# 1. REST API best practices

While flexibility is a significant advantage of REST API design, this same flexibility also makes it easier to create a problematic or underperforming API. For this reason, professional developers share best practices in REST API specifications.

The OpenAPI Specification (OAS) defines an interface for describing an API in a way that any developer or application can discover and fully understand its parameters and features. This information includes available endpoints, operations allowed on each, operation parameters, authentication methods, and other details. The latest version, OAS3, includes handy tools like the OpenAPI Generator to generate API clients and server stubs in different programming languages.

Securing a REST API starts with adopting industry best practices. Use hashing algorithms to protect passwords and HTTPS to ensure secure data transmission. An authorization framework like OAuth 2.0 can help limit the privileges of third-party applications.

Using a timestamp in the HTTP header, an API can also reject all requests arriving after a certain period. Parameter validation and JSON Web Tokens are other ways to ensure that only authorized clients can access the API.