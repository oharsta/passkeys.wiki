```mermaid
sequenceDiagram
    actor User
    participant Client
    participant Server
    participant Authenticator
    User->>Client: Click registration button
    Client->>Server: Request challenge
    Server->>Server: Create challenge 
    Server->>Server: Create user ID
    Server->>Client: Return challenge (XYZ) and user ID
    Client->>Authenticator: credentials.create(XYZ, userID)
    Authenticator->>User: User verification
    User->>User: Biometric proof
    User->>Authenticator: Verified 
    Authenticator->>Authenticator: Sign challenge / Create public / private keypair
    Authenticator->>Client: Public key, Credential ID and Signed challenge 
    Client->>Server: Signed challenge / Public key
    Server->>Server: Verify signature 
    Server->>Server: Store Public key and Credential ID for this user
    Server->>Client: Passkey created
```
