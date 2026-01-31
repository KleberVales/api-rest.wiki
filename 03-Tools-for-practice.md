# Postman or Insomnia → for testing APIs

Postman and Insomnia are popular tools used to test, debug, and document APIs without needing a frontend application.

They allow developers to send HTTP requests and analyze responses quickly and visually.

### Why Use API Testing Tools?

They help you:

- Test APIs independently of the frontend
- Validate HTTP methods (GET, POST, PUT, DELETE, PATCH)
- Inspect status codes, headers, and body
- Debug backend logic
- Simulate real client requests

### What You Can Do With Them

With Postman or Insomnia, you can:

- Define request method and URL
- Add headers (e.g., Authorization, Content-Type)
- Send request body (JSON, form-data, etc.)
- View response status codes
- Inspect response body and headers

# curl → command line for HTTP requests

### What is curl?

curl (Client URL) is a command-line tool used to send HTTP requests and interact with web servers and APIs directly from the terminal.

It supports many protocols, but it’s most commonly used with HTTP/HTTPS.

### Why Use curl?

curl is useful when you want to:

- Test APIs without a GUI
- Quickly debug endpoints
- Automate API calls in scripts
- Reproduce issues in CI/CD pipelines
- Work on remote servers without desktop tools

### Common HTTP Requests with curl

**GET request (default)**
```nginx
curl https://api.example.com/users
```

Returns the response body directly in the terminal.

**POST request**
```swift
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Ana","email":"ana@email.com"}'
```

**PUT request**
```ruby
curl -X PUT https://api.example.com/users/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Ana Souza","email":"ana.souza@email.com"}'
```






