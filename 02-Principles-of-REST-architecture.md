# 1. Principles of REST architecture

## 1.1 Client-server decoupling
## 1.2 Stateless
## 1.3 Caching capability
## 1.4 Uniform interface
## 1.5 Layered system architecture
## 1.6 Code on demand (optional)


---

||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---







# 1. Principles of REST architecture

At its most basic level, an API is a mechanism that allows an application or service to access a resource present in another application, service, or database. The application or service accessing the resources is the client, and the application or service containing the resource is the server.

Some APIs, such as SOAP or XML-RPC, impose a rigid framework on developers. But developers can create REST APIs using virtually any programming language and various data formats. The only requirement is that they follow the six REST design principles.

## 1.1 Client-server decoupling

The interface (client) is separate from the data storage (server). They evolve independently.

## 1.2 Stateless

Each client request to the server must contain all the information necessary to be understood. The server does not retain "memory" of the client between requests.

## 1.3 Caching capability

When possible, resources should be cached on either the client or server side. Server responses should also contain information about whether caching is allowed for the delivered resource. The goal is to improve client-side performance while simultaneously increasing server-side scalability.

## 1.4 Uniform interface

Communication between client and server follows a fixed and standardized contract. It includes 4 sub-rules:

a) Resource identification: Each resource is identified by a unique URL (not by the action).
b) Manipulation via representations: The client manipulates the resource through representations (JSON, XML), not the server's internal state.
c) Self-descriptive messages: Each message (request/response) contains metadata that explains how to process it.
d) HATEOAS (Hypermedia as the Engine of Application State) The server sends links in the response to indicate to the client what actions are possible to take next.

## 1.5 Layered system architecture

The client doesn't need to know if it's communicating directly with the server or with intermediaries (load balancers, caches, proxies).

## 1.6 Code on demand (optional)

REST APIs typically send static resources, but in certain cases, responses may also contain executable code (such as Java™ applets). In these cases, the code should only be executed on demand.

