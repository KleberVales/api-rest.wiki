# Authentication and authorization (JWT, OAuth2, Spring Security)

### Authentication and Authorization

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

# Pagination and filters in endpoints

# API versioning (/v1/clients)

# HATEOAS (links within the answers)