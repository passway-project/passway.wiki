Status: 🚧 In progress

## High level architecture goals

- All code is open source
- All data transfer is end-to-end encrypted
- Authentication is done via [WebAuthn](https://webauthn.io/)

### Client overview

#### Requirements

- Must handle user authentication
- Must maintain user data encryption key
	- It is up to the user to manage and safeguard this key
		- WebAuthn should make this relatively seamless and can largely automate backups and redundancy via service providers like Bitwarden, Apple, and Google
- Must be easily integrated into consuming apps
- Must support arbitrarily large file/data transfers

#### Design

- TypeScript-based SDK that gets installed into integrating client apps
- Provides a Web Component that implements authentication UI
	- Future goal: Support headless authentication so consumers can implement their own authentication UI
- Leverages [@simplewebauthn/browser](https://simplewebauthn.dev/docs/packages/browser) for WebAuthn operations
- Clients maintain a WebSocket connection to the server for user data operations
- User data is encrypted and decrypted on the client
- Unencrypted user data is never transmitted from the client


### Server overview

#### Requirements

- Must not have user data encryption keys
- Must support arbitrarily large file/data transfers
- Must support low latency data transfer
- Must support extremely large data storage (many terabytes)

#### Design

##### Authentication component

- Node-based application for passkey registration and authentication
	- Implemented as serverless (e.g. AWS Lambda or Vercel Functions) API
	- Leverages [@simplewebauthn/server](https://simplewebauthn.dev/docs/packages/server) for WebAuthn operations
	- Stores session data in a Redis data store that can be accessed by other back end components

##### Data transfer component

- Exposes a WebSocket interface for clients to connect to
	- Should be implemented with one of the options from [this list](https://github.com/facundofarias/awesome-websockets)
- Encrypted user data is streamed to and from the server via WebSocket connection
- Data is stored in MongoDB instance with [GridFS](https://www.mongodb.com/docs/manual/core/gridfs/) enabled (to support large file sizes)
- Smaller files (< 1MB) are cached in a write-through Redis layer
	- This is a performance optimization that can be deferred to a later iteration

----------------------------------

### Core user flows

#### Registration

> [Reference implementation](https://webauthn.io/)

1. Retrieve username from user
2. Get registration configuration data from the server
	- [Client-side trigger](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/templates/homepage/sections/webauthn_form.html#L503-L548)
	- [Server-side API handler](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/views/authentication_options.py#L13-L44)
3. If the specified username is already taken, return an error and abort
4. If the specified username is not already taken:
	1. Create passkey
		- [Application handler](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/templates/homepage/sections/webauthn_form.html#L549-L555)
		- [Library implementation](https://github.com/MasterKale/SimpleWebAuthn/blob/a169def3c663cb671cdc6bc6e00a4993944a61ae/packages/browser/src/methods/startRegistration.ts#L16-L117)
	2. [Send passkey to the server](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/templates/homepage/sections/webauthn_form.html#L557-L568)
	3. [Register passkey on the server](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/views/registration_verification.py#L14-L68)
		- [Store credentials in DB](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/services/credential.py#L26-L63)

#### Authentication

1. Retrieve username from user
2. Get registration configuration data from the server
	- [Client-side trigger](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/templates/homepage/sections/webauthn_form.html#L578-L597)
	- [Server-side API handler](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/views/authentication_options.py#L13-L44)
3. If the specified username does not exist, return an error and abort
4. If the specified username does exist:
	1. Retrieve passkey from WebAuthn
		- [Application handler](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/templates/homepage/sections/webauthn_form.html#L598-L609)
		- [Library implementation](https://github.com/MasterKale/SimpleWebAuthn/blob/a169def3c663cb671cdc6bc6e00a4993944a61ae/packages/browser/src/methods/startAuthentication.ts#L16-L117)
	2. [Send passkey to the server](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/templates/homepage/sections/webauthn_form.html#L611-L630)
	3. [Validate username and passkey](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/views/authentication_verification.py#L12-L47)
		- If username and passkey combination are not valid, return an error and abort
	4. [Log the user in](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/views/authentication_verification.py#L49-L51)
	5. [Create a new session cookie](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/services/session.py#L14-L18)
	
#### Logout

1. [Handle log out request](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/views/logout.py#L6-L9)
2. [Delete session cookie](https://github.com/duo-labs/webauthn.io/blob/3f2ea0e1072b655418f20c54dfd5b6a7cddd65da/_app/homepage/services/session.py#L20-L24)

----------------------------------

### Registration UI	

![Login/registratin mockup](https://private-user-images.githubusercontent.com/366330/335606256-ca737ab1-1b77-4bfe-82b3-ffc0d4a4e16c.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTcxNjQxNjgsIm5iZiI6MTcxNzE2Mzg2OCwicGF0aCI6Ii8zNjYzMzAvMzM1NjA2MjU2LWNhNzM3YWIxLTFiNzctNGJmZS04MmIzLWZmYzBkNGE0ZTE2Yy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNTMxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDUzMVQxMzU3NDhaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT03YTI2ZWMzNGQzNThiNGYwYzcyNzQ5ODAzMDNlMTkwMTg2ZjVjNzJlYTM0NDY0MTBmOTYwMmJhOGMyNjQ1MzZjJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.0euqmcsfdxiu_c6zGRxUFjKO03bzy2J6UISruKd4S0Q)

### Authentication UI

- Initial state: A form is presented for the user to sign up or log in

----------------------------------

### Client-server interaction

#### Authentication

This is described in "Core user flows."

#### Data read

- TODO

#### Data write

- TODO

----------------------------------

## Data Contract

- TODO

----------------------------------

## Abuse vectors

- TODO: Identify ways malicious actors may abuse this system (and then mitigate them)

## Resources

- https://simplewebauthn.dev/
    - https://simplewebauthn.dev/docs/packages/browser
    - https://simplewebauthn.dev/docs/packages/server
- https://github.com/facundofarias/awesome-websockets