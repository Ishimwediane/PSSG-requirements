```mermaid
flowchart TD
    SU[Student User]
    
    subgraph USER_MGMT [User Management Process]
        direction LR
        P1[1.1 Enter<br>Registration/Login Details]
        P2[1.2 Validate Input Format]
        P3[1.3 Verify Email & Password]
        P4[1.4 Hash & Store Password]
        P5[1.5 Generate JWT Token]
        P6[1.6 Request User Profile]
    end
    
    DB[User Accounts DB]
    
    SU --> P1
    P1 --> P2
    P2 --> P3
    P3 --> P4
    P4 --> DB
    P3 --> P5
    P5 --> SU[Return Token]
    SU --> P6
    P6 --> DB
    DB --> SU[Return Profile]
    
    %% Style for better visualization
    classDef process fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    class P1,P2,P3,P4,P5,P6 process
    classDef db fill:#f1f8e9,stroke:#33691e,stroke-width:2px
    class DB db
    classDef user fill:#fff3e0,stroke:#e65100,stroke-width:2px
    class SU user
```