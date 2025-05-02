```mermaid
sequenceDiagram
    participant User
    participant App
    participant useAuth Hook
    participant API
    participant LocalStorage

    Note over App: Initial Load
    App->>useAuth Hook: setupSession()
    useAuth Hook->>API: GET /session.php
    API-->>useAuth Hook: Session data (if exists)
    
    alt Session exists
        useAuth Hook->>LocalStorage: Store user data
    else No session
        useAuth Hook->>LocalStorage: Clear user data
    end

    Note over User,API: Login Process
    User->>App: Enter credentials
    App->>useAuth Hook: login(username, password)
    useAuth Hook->>API: POST /session.php with credentials
    API-->>useAuth Hook: Authentication result
    
    alt Authentication successful
        useAuth Hook->>LocalStorage: Store user data
        useAuth Hook-->>App: Return user data
        App-->>User: Redirect to home page
    else Authentication failed
        useAuth Hook-->>App: Return error
        App-->>User: Display error message
    end

    Note over User,API: Signup Process
    User->>App: Enter new account details
    App->>useAuth Hook: signup(username, password, confirmPassword)
    useAuth Hook->>API: POST /user.php with user details
    API-->>useAuth Hook: Registration result
    
    alt Registration successful
        useAuth Hook->>LocalStorage: Store user data
        useAuth Hook-->>App: Return user data
        App-->>User: Redirect to app
    else Registration failed
        useAuth Hook-->>App: Return error
        App-->>User: Display error message
    end

    Note over User,API: Logout Process
    User->>App: Request logout
    App->>useAuth Hook: logout()
    useAuth Hook->>API: DELETE /session.php
    API-->>useAuth Hook: Logout confirmation
    useAuth Hook->>LocalStorage: Clear user data
    useAuth Hook-->>App: Confirm logout
    App-->>User: Redirect to login page
```