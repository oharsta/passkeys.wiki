```mermaid
sequenceDiagram
    actor User
    participant Client
    participant Server
    participant Authenticator
    User->>Client: Sign in with passkey
    Client->>Server: Request challenge
    Server->>Server: Create challenge 
    Server->>Client: Return challenge (XYZ)
    Client->>Authenticator: credentials.get(XYZ)
    Authenticator->>User: User verification
    User->>User: Biometric proof
    User->>Authenticator: Verified 
    Authenticator->>Authenticator: Sign challenge
    Authenticator->>Client: Username, Credential ID and Signed challenge 
    Client->>Server: Signed challenge, Username and Credential ID
    Server->>Server: Look up public key
    Server->>Server: Verify signature 
    Server->>Client: Sign in
```