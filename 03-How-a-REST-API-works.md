# 1. How a REST API works

REST APIs communicate via HTTP requests to perform standard database functions, such as creating, reading, updating, and deleting records (also known as CRUD) on a resource.

For example, a REST API would use a GET request to retrieve a record. A POST request creates a new record. A PUT request updates a record, and a DELETE request deletes one. All HTTP methods can be used in API calls. A well-designed REST API is similar to a website running in a web browser with built-in HTTP functionality.

The state of a resource at a given instant, or timestamp, is known as the resource representation. This information can be sent to the client in virtually any format, such as JSON (JavaScript Object Notation), HTML, XLT, Python, PHP, or plain text. JSON is popular because it can be read by both humans and machines and is language-neutral.

Request headers and parameters are also important in REST API calls, as they include important identifying information such as metadata, authorizations, Uniform Resource Identifiers (URIs), cache, cookies, and more. Request and response headers, along with conventional HTTP status codes, are used in well-designed REST APIs.