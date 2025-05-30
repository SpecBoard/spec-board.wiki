# Technical Design Document
The application is built in microservice architecture with event store.
The event store is guarantee to storing the history.

# Architecture
Services:
- **Client**: Frontend Client.
- **BFF**: Backend for Frontend. Responsible for authenticating the user and provides single API endpoint for the frontend.
- **SpecStore**: Event store.
- **SpecProfile**: Read model for storing the user profiles.
- **SpecProduct**: Read model for storing the current status of the product.
- **Message Broker**: Supports decoupled connection between services.
- **Database**: Storing data.

## Communucation Flow
```mermaid
sequenceDiagram
    autonumber

    actor user as User
    participant bff as BFF
    participant sso as SSO Provider
    participant store as SpecStore
    participant profile as SpecProfile
    participant product as SpecProduct
    participant message as Message Broker
    participant database as Database

    user->>sso: Authenticate
    sso-->>user: Authenticated User

    rect rgba(135, 206, 250, 0.5)
    user->>bff: Send Command
    bff->>store: Send Store Event
    store->>database: Persist Event
    store->>message: Publish Event

    alt is profile related
    message->>profile: Consume Event
        profile->>database: Persist
        profile->>message: Publish Event
    end

    alt is product related
    message->>product: Consume Event
        product->>database: Persist
        product->>message: Publish Event
    end

    message->>bff: Consume Event
    bff->>user: Notify Client
    end

    rect rgba(255, 215, 0, 0.4)
        user->>+bff: Send Query
        alt is needed
        bff->>profile: Query Data
        end
        alt is needed
        bff->>product: Query Data
        end
        bff->>-user: Response
    end
```

Communications between client and frontend happens via HTTPS or via SignalR connections. Communications between server services happens via http or via message queue.
