Status: 💡 Seeking feedback

# Passway

Passway enables anonymous and secure user authentication and cloud storage. It is meant to be a hosted web service that apps can integrate with. The direct users of Passway are app developers who want provide anonymous authentication and cloud-based data storage to their users. The users of those apps are Passway's downstream users.

## High level architecture goals

- All code is open source
    - Client code: GPL
    - Server code: [BUSL](https://fossa.com/blog/business-source-license-requirements-provisions-history/)
- All data transfer is end-to-end encrypted
    - Unencrypted data is never transmitted from clients
        - Exception: Functionally necessary, non-sensitive metadata will be transmitted from client to server unencrypted
- Authentication is done via [WebAuthn](https://webauthn.io/)
- Stack can be self-hosted
- Data can be securely shared between users

### Client overview

#### Requirements

- Must handle user authentication
- Must never expose user's private keys
- Must manage user data encryption key (their WebAuthn public key)
    - It is up to the user to manage and safeguard this key
        - WebAuthn should make this relatively seamless and can largely automate backups and redundancy via service providers like Bitwarden, Apple, and Google
- Must be easily integrated into consuming apps
- Must support arbitrarily large data transfers
- Must support many concurrent users

#### Design

- TypeScript-based SDK that gets installed into integrating client apps
- Provides a Web Component that implements authentication UI
    - Future goal: Support headless authentication so consumers can implement their own authentication UI
- Leverages [@simplewebauthn/browser](https://simplewebauthn.dev/docs/packages/browser) for WebAuthn operations
- Clients maintain a WebSocket connection to the server for user data operations
- Unencrypted user data is never transmitted from the client

##### Data upload

- Encrypts each data chunk with user's public key before sending it to the server
- For large data uploads, chunks are stored to IndexedDB prior to uploading when it is available (this avoids loading the entire content in memory)

##### Data download

- Decrypts each data chunk with the user's private key as they are received from the server
- Chunks are cached to IndexedDB when it is available (this avoids storing the entire content in memory)

### Server overview

#### Requirements

- Must support arbitrarily large data transfers
- Must support low latency data transfer
- Must support extremely large data storage (many terabytes)

#### Design

![System design diagram](https://private-user-images.githubusercontent.com/366330/336868688-b6b176f0-0053-4126-b991-eb153544b025.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTc1OTYxNTYsIm5iZiI6MTcxNzU5NTg1NiwicGF0aCI6Ii8zNjYzMzAvMzM2ODY4Njg4LWI2YjE3NmYwLTAwNTMtNDEyNi1iOTkxLWViMTUzNTQ0YjAyNS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNjA1JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDYwNVQxMzU3MzZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1lNjlhZTcxMTBjZTRjYThkM2FiZjM3YTdlNmRkN2Y2ODNhMWUyZTRlNjBiYmMxNWQ0ZWM5ZTBjNjQ0NmYyOTBmJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.V2uqtVTTDU046G-3hZxcMrrzzfR47gJz0yyh019DfEk)

##### Authentication component

- Node-based application for passkey registration and authentication
    - Implemented as serverless API with [Koa](https://koajs.com/) or similar
    - Leverages [@simplewebauthn/server](https://simplewebauthn.dev/docs/packages/server) for WebAuthn operations
    - Stores session data in a Redis data store that can be accessed by other back end components
- Set up behind NGINX + [modsecurity](https://github.com/owasp-modsecurity/ModSecurity-nginx) to guard against DDoS attacks
- Stores user data (such as username and public key) in the data managment component (outlined below)

##### Data transfer component

- Exposes a WebSocket interface for clients to connect to
    - Should be implemented with one of the options from [this list](https://github.com/facundofarias/awesome-websockets)
- Encrypted user data is streamed to and from the server via WebSocket connection
- Smaller content (< 1MB) is cached in a write-through Redis layer
    - This is a performance optimization that can be deferred to a later iteration
- Socket connections that do not provide a valid user ID + session token are rejected and closed
- Socket connection concurrency is limited by a configurable number (a good default could be 50)

##### Data management component

- Data is stored in MongoDB instance with [GridFS](https://www.mongodb.com/docs/manual/core/gridfs/) enabled (to support large content sizes)
- Data is written one partial chunk at a time
    - This is done to enable storing of arbitrarily large content and keep memory overhead low
- Stores both metadata on individual users (such as their username and public key) and their application data
- Defines a quota of available storage for a given user ID (configurable, but a good default could be 10 GB)
    - When quota is exceeded, write operations fail with a descriptive error message
- Data write operations are atomic upserts
    - When a data stream is received, it is stored in a temporary MongoDB record and then moved to the record specified by the associated `content-key` once all chunks are received
        - This is done to ensure that data is not corrupted if streams are interrupted
- Stale data can be set to be evicted at a configurable interval
- Data associated with a stale (unused) Passkey can set to be evicted at a configurable interval
- Scaling is done horizontally via [MongoDB sharding](https://www.mongodb.com/docs/manual/sharding/)

* * *

### Core user flows

#### Registration

> [Reference implementation](https://webauthn.io/)

1.  Retrieve username from user
2.  Get registration configuration data from the server
    - [Client-side trigger](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/templates/homepage/sections/webauthn_form.html#L503-L548)
    - [Server-side API handler](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/views/authentication_options.py#L13-L44)
3.  If the specified username is already taken, return an error and abort
4.  If the specified username is not already taken:
    1.  Create passkey
        - [Application handler](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/templates/homepage/sections/webauthn_form.html#L549-L555)
        - [Library implementation](https://github.com/MasterKale/SimpleWebAuthn/blob/a169def3c663cb671cdc6bc6e00a4993944a61ae/packages/browser/src/methods/startRegistration.ts#L16-L117)
    2.  [Send passkey to the server](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/templates/homepage/sections/webauthn_form.html#L557-L568)
    3.  [Register passkey on the server](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/views/registration_verification.py#L14-L68)
        - [Store credentials in DB](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/services/credential.py#L26-L63)

#### Authentication

1.  Retrieve username from user
2.  Get registration configuration data from the server
    - [Client-side trigger](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/templates/homepage/sections/webauthn_form.html#L578-L597)
    - [Server-side API handler](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/views/authentication_options.py#L13-L44)
3.  If the specified username does not exist, return an error and abort
4.  If the specified username does exist:
    1.  Retrieve passkey from WebAuthn
        - [Application handler](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/templates/homepage/sections/webauthn_form.html#L598-L609)
        - [Library implementation](https://github.com/MasterKale/SimpleWebAuthn/blob/a169def3c663cb671cdc6bc6e00a4993944a61ae/packages/browser/src/methods/startAuthentication.ts#L16-L117)
    2.  [Send passkey to the server](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/templates/homepage/sections/webauthn_form.html#L611-L630)
    3.  [Validate username and passkey](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/views/authentication_verification.py#L12-L47)
        - If username and passkey combination are not valid, return an error and abort
    4.  [Log the user in](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/views/authentication_verification.py#L49-L51)
    5.  [Create a new session cookie](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/services/session.py#L14-L18)

#### Logout

1.  [Handle log out request](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/views/logout.py#L6-L9)
2.  [Delete session cookie](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/services/session.py#L20-L24)

* * *

### Authentication UI

- Initial state: A form is presented for the user to sign up or log in  
    ![Login/registratin mockup](https://private-user-images.githubusercontent.com/366330/335606256-ca737ab1-1b77-4bfe-82b3-ffc0d4a4e16c.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTcxNjQxNjgsIm5iZiI6MTcxNzE2Mzg2OCwicGF0aCI6Ii8zNjYzMzAvMzM1NjA2MjU2LWNhNzM3YWIxLTFiNzctNGJmZS04MmIzLWZmYzBkNGE0ZTE2Yy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNTMxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDUzMVQxMzU3NDhaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT03YTI2ZWMzNGQzNThiNGYwYzcyNzQ5ODAzMDNlMTkwMTg2ZjVjNzJlYTM0NDY0MTBmOTYwMmJhOGMyNjQ1MzZjJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.0euqmcsfdxiu_c6zGRxUFjKO03bzy2J6UISruKd4S0Q)

### Registration UI

The registration experience depends on the user agent. Passway defers this concern to [`navigator.credentials.create`](https://developer.mozilla.org/en-US/docs/Web/API/CredentialsContainer/create).

For example, here's the registration flow on Firefox with Bitwarden (a password manager) integrated:

![WebAuthn registration UI](https://private-user-images.githubusercontent.com/366330/335879675-fcb705c0-f9c4-4658-935e-d61f8b398746.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTczNDM3OTMsIm5iZiI6MTcxNzM0MzQ5MywicGF0aCI6Ii8zNjYzMzAvMzM1ODc5Njc1LWZjYjcwNWMwLWY5YzQtNDY1OC05MzVlLWQ2MWY4YjM5ODc0Ni5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNjAyJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDYwMlQxNTUxMzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT04YWJkMDBiODBjNzQwODgzYjQ2Mjc1N2UwOTMyOTU4ZmM1NzNlY2UzMTQzZGFhZjEzN2RlMzA0NWZhZDcyZDhjJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.Vbta5pBN1EnJTbq4fYlIMuPkEvf5zVrJb-UKDH9IK5A)

Here's the registration flow for Chromium (with no third-party password manager integration):

![WebAuthn registration with Chromium](https://private-user-images.githubusercontent.com/366330/335880305-8a491ecb-ad5f-43d8-ba55-16e8254f03ec.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTczNDQzODksIm5iZiI6MTcxNzM0NDA4OSwicGF0aCI6Ii8zNjYzMzAvMzM1ODgwMzA1LThhNDkxZWNiLWFkNWYtNDNkOC1iYTU1LTE2ZTgyNTRmMDNlYy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNjAyJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDYwMlQxNjAxMjlaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1lNWUwNThmNzUxYzlkOTBmNDk0NmQxMGIxODY0Zjk2MzM0YjU4YmE3ZTk1ODU2YjM3ZGUyYWEwN2I3OWYxZTBmJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.Z4CAoAu12CV0t2TaeyEkGKFf2ZWowb8R-zWnidRK7Yc)

* * *

### Client-server interaction data contract

#### Authentication

This is the REST API flow described in "Core user flows."

Get authentication options to configure client passkeys with:

```
POST /v1/authentication/options
```

Verify the response from a WebAuthn registration ceremony:

```
POST /v1/registration/verification
```

Verify the response from a WebAuthn authentication ceremony:

```
POST /v1/authencation/verification
```

Delete passkey on the server:

```
DELETE /v1/credential/:credentialId/delete
```

#### Content retrieval

This is done via an established WebSocket connection.

Message payload:

```js
{
    "operation": "DATA_REQUEST",
    "user-id": "<some user ID>",
    "content-key": "<some content key>",
    "token": "<session token>"
}
```

If the request is valid, the server would then send partial chunks of content data via sequential WebSocket frames that look like:

```js
{
    "operation": "DATA_RESPONSE",
    "error": null,
    "user-id": "<some user ID>",
    "content-key": "<some content key>",
    "data-chunk-index" 0, // Or whatever the index of the chunk is
    "data-chunk-length": 1024, // Or however many data chunks there are
    "data-chunk": "<encrypted chunk of data>"
}
```

If the request is invalid:

```js
{
    "operation": "DATA_RESPONSE",
    "error": {
        "code": 1, // Or whatever the error code integer is
        "message": "Invalid authentication" // Or whatever the error message is
    },
    "user-id": "<some user ID>",
    "content-key": "<some content key>"
}
```

#### Content uploading

This is done via an established WebSocket connection.

Message payload:

```js
{
    "operation": "DATA_WRITE",
    "user-id": "<some user ID>",
    "content-key": "<some content key>",
    "token": "<session token>",
    "content-key": "<some content key>",
    "data-chunk-index" 0, // Or whatever the index of the chunk is
    "data-chunk-length": 1024, // Or however many data chunks there are
    "data-chunk": "<encrypted chunk of data>",
    "error": null
}
```

Upon successful receipt of a chunk, the server would respond with the following success message:

```js
{
    "operation": "DATA_RECEIVED",
    "complete": false, // Will be true for the final chunk
    "user-id": "<some user ID>",
    "content-key": "<some content key>",
    "data-chunk-index" 0, // Or whatever the index of the chunk is
    "data-chunk-length": 1024, // Or however many data chunks there are
    "error": null
}
```

#### User data retrieval

This is done via an established WebSocket connection.

Message payload:

```js
{
    "operation": "USER_DATA_REQUEST",
    "user-id": "<some user ID>"
}
```

Response if user exists:

```js
{
    "operation": "USER_DATA_RESPONSE",
    "user-id": "<some user ID>",
    "error": null,
    "publicKey": "<public key for user-id>"
}
```

Response if user does not exists:

```js
{
    "operation": "USER_DATA_RESPONSE",
    "user-id": "<some user ID>",
    "error": {
        "code": 1, // Or whatever the error code integer is
        "message": "User not found" // Or whatever the error message is
    }
}
```

### Data sharing

Users should be able to securely share data with each other through Passway. This can be deferred to a post-MVP iteration, but the initial design should account for it.

#### Flow

Assuming User A wants to share data with User B:

- User A produces a one-time use message containing a random key and content metadata (such as its ID), and encrypts their data with it
- User A sends the encrypted message to the server to be stored (like any other data)
- User A retrieves the public key of User B from the server
- User A encrypts a message containing the one-time message key and nonsensitive metadata about the shared data with User B's public key
- User A sends the encrypted metadata message to the server to an "inbox" on the server for user B
- User B retrieves the encrypted metadata message from their inbox on the server
- User B decrypts the metadata message with their private key which contains content ID and decryption password
- User B retrieves the encrypted content from the server
- User B decrypts the downloaded content

## Pitfalls with this design

- User loses access to passkey
    - User's access to their data is lost
    - Data may be evicted after being stale for a configurable period of time

## Resources

- https://simplewebauthn.dev/
    - https://simplewebauthn.dev/docs/packages/browser
    - https://simplewebauthn.dev/docs/packages/server
- https://github.com/facundofarias/awesome-websockets