
## API

API is application programming Interfaces enable an application to interact with other application through exposed functionality. In EG, an API consists of a group of public endpoints


## API Consumer

The user of API. It represents both user and client application.

## API Endpoint

An API endpoint is a external endpoint with a URI that is publicly exposed by EG for external consumption by an API consumer.


## Basic Authentication

Authenticate the user via username and password when making an API request through EG.


## Express Gateway Core

The EG Core components:
- TLS and SNI
- Support for Express Middleware and decoration of Express Middleware
- CORS
- Simple Logging
- TODO


## CORS

EG provides CORS support via the cors node package. The parameters are passed through to the cors.


## Data store

A persistent form of storage of EG application and configuration data.


## Endpoint

An endpoint is a reference to a URI.  EG has two types of endpoints:
- API endpoints
- service endpoints


## EG

Express Gateway

## Express.js (Express)

A web application framework for Node.js, that has become a standard server framework for Node.js.


## Express Middleware

Node.js modules developed for Express that contain functions that have access to the request object, the response object, and the next middleware function in the application’s request-response cycle.


## Data store connector

A connector to the data store. Out of the box, EG will support Redis, Postgres and other data stores.


## Hot Reload

EG allows the changes of some of the config without restarting the starting the services.


## JWT

EG support the authentication request via a JWT token. Requests will need to supply an Authentication header with the value formatted as JWT <token>.


## Key Authentication

Authenticate the key of "user A" held by "user B" does in fact belong to "user A" and vice versa.


## Logging

EG provides capability for simple logging. The only parameter is message, with a string specifying the message to log. This can include placeholders using the JavaScript ES6 template literal syntax.


## Microservices

An approach to developing a single application as a suite of small services, each running in its own process and communicating with HTTP resource API over the EG.


## OAuth2

The OAuth 2.0 per RFC 6749 is an authorization framework that describes a number of grants for a client application to acquire an access token (represents a user’s permission to access their data) which can be used to authenticate a request to an API endpoint via EG.


## Rate-Limiting

A policy in EG to limit the consumption of an API to a certain number of requests per period of time.


## RBACL

EG uses RBACL (Role Based Access Control List) as list of permissions attached to an object that defines around roles and privileges. It specifies which users or system processes are granted access to objects, as well as what operations are allowed on given objects. [1] Each entry in a typical ACL specifies a subject and an operation. For instance, if a file object has an ACL that contains (Alice: read,write; Bob: read), this would give Alice permission to read and write the file and Bob to only read it.


## Pipeline

Group of policies in EG such OAuth, Rate Limiter, Logging and etc.


## Plugin

An extension to Express Gateway. A plugin is used for bundling, delivery and extending the EG in capabilities and features beyond the EG core.
Plugins can contain:
- policies
- conditionals
- params
- actions


## Policy

Functions that define the behavior and control of EG such as authentication type, rate limiter and etc. Policies are implemented as Express Middleware and decorated using: conditionals, params, and actions to evaluate and execute policies.


## Processor (deprecated)

The former term for policy


## Proxy

EG facilitate the requests from clients calling an endpoint and forwards the request to the another endpoint.
- API proxy scenario: an API endpoint registered with EG is called, a pipeline and its policies are executed and the request is then forwarded to the service endpoint.
- Microservice/Service proxy scenario: a service endpoint registered with EG is called, a pipeline and its policies are executed and the request is then forwarded to another service endpoint. 

## Service Endpoint

An service endpoint is an internal endpoint with a URI that is made known to EG to forward requests to.


## TLS

EG supports TLS, including SNI (domain-specific TLS certificates)


## URI

Unique Resource Identifier


## URL Rewriting

EG allows the URL path to be modified using regular expressions. This can be useful if the target URL that needs to be proxied to is different from the request.

