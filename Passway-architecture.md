Status: 💡 Seeking feedback ([please leave it here](https://github.com/passway-project/passway/discussions/2))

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
- Can be run on a laptop for local development
- Can be deployed in a data center and horizontally scaled out

### Registration and authentication strategy

Registration and authentication will be based on an unorthodox use of WebAuthn. WebAuthn is meant for authenticating with server-based web services via passkeys (implemented with public/private key cryptography). Though effective, this does not meet Passway's needs because the passkey's private key is not accessible to application code. To work around this, the public/private key pair will be generated on the client, encrypted, and then stored on the server for later retrieval by the client.

#### Registration

1. User initiates registration ceremony and provides their desired user name
2. User name and a client-side generated random ID string are provided to [`navigator.credentials.create()`](https://developer.mozilla.org/en-US/docs/Web/API/CredentialsContainer/create) as [`publicKey`](https://developer.mozilla.org/en-US/docs/Web/API/CredentialsContainer/create#publickey). The user will be prompted to authenticate (typically via a biometric device) and the passkey will then be created.
3. The user will then be prompted to "log in" for the first time by re-authenticating (typically via a biometric device). This will call [`navigator.credentials.get()`](https://developer.mozilla.org/en-US/docs/Web/API/CredentialsContainer/get) and result in a [`PublicKeyCredential`](https://developer.mozilla.org/en-US/docs/Web/API/PublicKeyCredential) that contains a [`AuthenticatorAssertionResponse`](https://developer.mozilla.org/en-US/docs/Web/API/AuthenticatorAssertionResponse).
    - [`PublicKeyCredential.id`](https://developer.mozilla.org/en-US/docs/Web/API/PublicKeyCredential/id) (`id` for short) is treated as a user ID to identify the client to the server
	- [`AuthenticatorAssertionResponse.userHandle`](https://developer.mozilla.org/en-US/docs/Web/API/AuthenticatorAssertionResponse/userHandle) (`userHandle` for short) is treated as an encryption/decryption key. It **must never** be sent to the server.
	- Note: `id` and `userHandle` are only available in the `navigator.credentials.get()` response and not `navigator.credentials.create()`, thus necessitating the user to re-authenticate
4. The client generates a public/private key and encrypts it with `userHandle` as the key
5. The client sends a registration POST request to the server with the `id`, the encrypted public key, and unencrypted public key in the payload
	- The server will store the encrypted public key and unencrypted public key
6. If successful, the server will generate a random challenge string and encrypt it with the unencrypted public key
7. The server will respond with a `200` status code with the encrypted challenge string in the payload
8. The client will attempt to decrypt the encrypted challenge string with its private key and send it back to the server
9. The server will verify that the decrypted challenge string matches what it generated
10. If successful, the server will generate a session token and return it to the client in a `200` response

> [!NOTE]
> **Why `userHandle` as the encryption key**: Though counterintuitive semantically, application code has influence over the size of `userHandle` data but not the size of `id`. Bigger is better when it comes to encryption keys, so that is what's used to secure data before sending it to the server. 
> 
> `id` and `userHandle` are the only stable strings that are stored with the passkey, so a more semantically sensible property of the passkey cannot be used for identification and decryption purposes.
>
> It should be safe to depend on these properties as Passway uses them, as they are a part of W3C specifications:
>   - https://w3c.github.io/webauthn/#ref-for-dom-credential-id
>   - https://w3c.github.io/webauthn/#dom-authenticatorassertionresponse-userhandle

![Registration flow diagram](https://github.com/passway-project/passway/assets/366330/f58f5d56-f84f-41ed-9ce9-969b54b7256a)

#### Authentication

1. User initiates an authentication ceremony and provides their user name
2. User name is provided to [`navigator.credentials.get()`](https://developer.mozilla.org/en-US/docs/Web/API/CredentialsContainer/get), prompting the user to provide biometric identitfication. If successful, this will result in a [`PublicKeyCredential`](https://developer.mozilla.org/en-US/docs/Web/API/PublicKeyCredential) that contains a [`AuthenticatorAssertionResponse`](https://developer.mozilla.org/en-US/docs/Web/API/AuthenticatorAssertionResponse).
    - [`PublicKeyCredential.id`](https://developer.mozilla.org/en-US/docs/Web/API/PublicKeyCredential/id) (`id` for short) is treated as a user ID to identify the client to the server
	- [`AuthenticatorAssertionResponse.userHandle`](https://developer.mozilla.org/en-US/docs/Web/API/AuthenticatorAssertionResponse/userHandle) (`userHandle` for short) is treated as an encryption/decryption key. It **must never** be sent to the server.
3. The client sends a GET authentication request with the user `id` as the `X-Passway-User-Id` header
4. The server looks up the encrypted private key and decrypted public key data associated with `id`. If found, the server generates a random challenge string and encrypts it with the decrypted public key. The server returns the encrypted private key, decrypted public key, and encrypted challenge string in a `200` response.
5. The client decrypts the encrypted private key data with the local `userHandle` as the key and returns the result to the server
6. If the decrypted challenge string matches what the server generated, the server creates a session token and returns it to the client

![Authentication flow diagram](https://github.com/passway-project/passway/assets/366330/71e395a4-8113-4e92-9d60-69b68ca9959d)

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
- Leverages [tus](https://tus.io/) for streamed content upload
- Unencrypted user data is never transmitted from the client

> [!NOTE]
> **Why tus**: [tus](https://tus.io/) appears to provide a clean abstraction for streaming data from a client to server. Data must be streamed to avoid loading large content data objects in client memory and keep resource usage low.

##### Data upload

- Encrypts each data chunk with user's public key before sending it to the server
- For large data uploads, chunks are stored to IndexedDB prior to uploading when it is available (this avoids loading the entire content in memory)
- tus is used to transfer data to the server

##### Data download

- Decrypts each data chunk with the user's private key as they are received from the server
- Chunks are cached to IndexedDB when it is available (this avoids storing the entire content in memory)

### Server overview

#### Requirements

- Must support arbitrarily large data transfers
- Must support low latency data transfer
- Must support extremely large data storage (many terabytes)

#### Design

##### System architecture

![System design diagram](https://github.com/passway-project/passway/assets/366330/af9cd726-49e2-423f-babf-0e7d0456983f)

###### Authentication component

- Node-based application for passkey registration and authentication
    - Implemented as serverless API with [Koa](https://koajs.com/) or similar
    - Leverages [@simplewebauthn/server](https://simplewebauthn.dev/docs/packages/server) for WebAuthn operations
    - Stores session data in a [Valkey](https://valkey.io/) data store that can be accessed by other back end components
- Set up behind NGINX + [modsecurity](https://github.com/owasp-modsecurity/ModSecurity-nginx) to guard against DDoS attacks
- Stores user data (such as username and public key) in the data management component (outlined below)

> [!NOTE]
> **Why Koa**: The authentication API is pretty unexotic, so a conventional web app framework should suffice. Koa is the successor to Express.js, which would probably also meet the needs of the project, but is outdated.

> [!NOTE]
> **Why NGINX**: NGINX is a tried-and-true solution for managing high traffic load to web servers. The request load management needs of Passway are not particularly unique.

> [!NOTE]
> **Why Valkey**: Valkey is the open source successor to Redis. Redis would also work well, but [its license terms](https://redis.io/legal/licenses/) are not a good fit for Passway.

###### Data transfer component

- Uses [tus-node-server](https://github.com/tus/tus-node-server) to receive content upload streams and pipe them to MinIO data storage
- Authenticates requests by comparing `Authorization` header to what's available in the Authentication system's session store

###### Data management component

- User account information and metadata is stored in PostGres
  - This PostGres DB also contains tables that associate user accounts to user content objects
- User content is stored in [MinIO](https://min.io/)
	- The data storage back end should be treated as an implementation detail. There should be a common interface that allows users to swap MinIO for another data store such as S3 or MongoDB
	- Stores both metadata on individual users (such as their username and public key) and their application data
	- Scaling is done horizontally via [MinIO Server Pools](https://min.io/product/scalable-object-storage)
    - When quota is exceeded, write operations fail with a descriptive error message
	- Data write operations are atomic upserts
		- When a data stream is received, it is stored in a temporary MinIO object and then moved to the object specified by the associated `content-key` once all chunks are received
			- This is done to ensure that data is not corrupted if streams are interrupted
- Defines a quota of available content storage for a given user ID (configurable, but a good default could be 10 GB)
- Content associated with a stale (unused) Passkey can be set to be evicted at a configurable interval, along with the passkey
  - This is intended to be an abuse mitigation (e.g. a malicious user storing useless data to consume DB space) and resource management mechanism 

> [!NOTE]
> **Why PostGres**: User account CRUD operations are likely to be most straightforward with a relational database, and PostGres seems to be as good of an option as any.

> [!NOTE]
> **Why MinIO**: The user content that Passway stores will be encrypted before it reaches the server. This reduces the server to being little more than a dumb data store for which [object storage](https://cloud.google.com/learn/what-is-object-storage) seems like a good fit. MinIO also supports [streamed uploads](https://min.io/docs/minio/linux/developers/javascript/API.html#putObject), which is necessary for managing memory usage. MinIO is also S3-compatible, so it should also work nicely with [tus's S3/Node adapter](https://github.com/tus/tus-node-server/tree/main/packages/s3-store).

### Authentication UI

- Initial state: A form is presented for the user to sign up or log in  
    ![Login/registration mockup](https://github.com/passway-project/passway/assets/366330/d8c52d6b-16aa-4f1b-8993-36aed4b8099d)


### Registration UI

The registration experience depends on the user agent. Passway defers this concern to [`navigator.credentials.create`](https://developer.mozilla.org/en-US/docs/Web/API/CredentialsContainer/create).

For example, here's the registration flow on Firefox with Bitwarden (a password manager) integrated:

![WebAuthn registration UI](https://github.com/passway-project/passway/assets/366330/b90adbae-a339-43a0-ac01-5dfc4cc64904)


Here's the registration flow for Chromium (with no third-party password manager integration):

![WebAuthn registration with Chromium](https://github.com/passway-project/passway/assets/366330/cfbcbd39-d5ae-409b-9a4a-0458879f7159)


### Client-server interaction data contract

#### Registration

Route:

```
POST /v1/user
```

Headers:

```
X-Passway-User-Id: "<user ID>"
```

Payload:

```js
{
	"publicKey": "<unencrypted public key>",
	"privateKey": "<encrypted private key>",
}
```

Response:

```js
{
	"challenge": "<encrypted challenge string>"
}
```

#### Authentication

Route:

```
GET /v1/user
```

Headers:

```
X-Passway-User-Id: "<user ID>"
```

Response:

```js
{
	"challenge": "<encrypted challenge string>",
	"publicKey": "<unencrypted public key>",
	"privateKey": "<encrypted private key>",
}
```

-----------------------

Route:

```
POST /v1/authenticate
```

Headers:

```
X-Passway-User-Id: "<user ID>"
```

Payload:

```js
{
	"challenge": "<unencrypted challenge string>",
}
```

Response:

```js
{
	"token": "<session token>"
}
```

#### Content retrieval

Route:

```
GET /v1/content/:contentKey
```

Headers:

```
Authorization: "<session token>"
X-Passway-User-Id: "<user ID>"
```

If the request is valid, the server would then respond with an HTTP `200` response along with the encrypted content as binary data. If the request is invalid, the server would respond with the appropriate [HTTP status code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) and error message.

#### Content uploading

This is done via [tus-js-client](https://github.com/tus/tus-js-client).

Route:

```
POST /v1/content/:contentKey
```

Headers:

```
Authorization: "<session token>"
X-Passway-User-Id: "<user ID>"
```

The request payload is the encrypted content as binary data. **The specific details and behavior of this API may change as a result of tus implementation details and requirements.**

#### User data retrieval

Route:

```
GET /v1/user
```

Headers:

```
Authorization: "<session token>"
X-Passway-User-Id: "<user ID>"
```

`200` response if user exists:

```js
{
    "user-id": "<some user ID>",
    "error": null,
    "publicKey": "<public key for user-id>"
}
```

Or an error with a message and appropriate HTTP status.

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