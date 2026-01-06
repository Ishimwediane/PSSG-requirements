```mermaid
flowchart TD
    SU[Student User]
    
    subgraph SCHEDULE_GEN [Schedule Generation]
        SG1[3.1 Request Schedule<br>Generation]
        SG2[3.2 Fetch Courses]
        SG3[3.3 Fetch Availability]
        SG4[3.4 Compute Weights]
        SG5[3.5 Create Study Blocks]
        SG6[3.6 Resolve Conflicts<br>& Optimize]
        SG7[3.7 Save Final Schedule]
    end
    
    subgraph NOTIFICATION_SYS [Notification System]
        NS1[3.10 Detect Upcoming<br>Session]
        NS2[3.11 Send Notification]
        NS3[3.12 Detect Missed<br>Session]
    end
    
    subgraph TRACKING_REPORT [Tracking & Reporting]
        TR1[3.8 Mark Session<br>Complete/Missed]
        TR2[3.9 Generate Report]
    end
    
    DB1[Courses DB]
    DB2[Availability DB]
    DB3[Schedule DB]
    DB4[Study Logs DB]
    NS[Notification Service]
    
    %% Schedule Generation Flow
    SU --> SG1
    SG1 --> SG2
    SG2 --> DB1
    DB1 --> SG2
    SG1 --> SG3
    SG3 --> DB2
    DB2 --> SG3
    SG2 & SG3 --> SG4
    SG4 --> SG5
    SG5 --> SG6
    SG6 --> SG7
    SG7 --> DB3
    DB3 --> SU[Return Schedule]
    
    %% Notification Flow
    DB3 --> NS1
    NS1 --> NS2
    NS2 --> NS
    NS --> SU
    DB3 --> NS3
    NS3 --> SU[Alert Missed]
    
    %% Tracking Flow
    SU --> TR1
    TR1 --> DB4
    DB4 --> TR2
    TR2 --> SU[Display Report]
    
    %% Styling
    classDef process fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    class SG1,SG2,SG3,SG4,SG5,SG6,SG7,NS1,NS2,NS3,TR1,TR2 process
    
    classDef db fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    class DB1,DB2,DB3,DB4 db
    
    classDef service fill:#e8f5e8,stroke:#2e7d32,stroke-width:2px
    class NS service
    
    classDef user fill:#fff3e0,stroke:#e65100,stroke-width:2px
    class SU user
```