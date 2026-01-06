```mermaid
flowchart TD
    SU[Student User]
    
    subgraph COURSE_MGMT [Course Management]
        C1[2.1 Add/Edit/Delete Course]
        C2[2.2 Validate Course Details]
    end
    
    subgraph AVAILABILITY_MGMT [Availability Management]
        A1[2.4 Select Weekly Availability]
        A2[2.5 Validate Time Slots]
        A3[2.6 Retrieve Availability]
    end
    
    subgraph SCHEDULE_OPS [Schedule Operations]
        S1[2.7 Modify Study Session]
        S2[2.8 Check Conflict with Availability]
        S3[2.9 Return Updated Schedule]
    end
    
    DB1[Courses DB]
    DB2[Availability DB]
    DB3[Schedule DB]
    
    SU --> C1
    C1 --> C2
    C2 --> DB1
    DB1 --> C3[2.3 Retrieve Course List]
    C3 --> SU
    
    SU --> A1
    A1 --> A2
    A2 --> DB2
    DB2 --> A3
    A3 --> SU
    
    SU --> S1
    S1 --> S2
    S2 --> DB2
    DB2 --> S2
    S2 --> DB3
    DB3 --> S3
    S3 --> SU
    
    %% Styling
    classDef process fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px
    class C1,C2,C3,A1,A2,A3,S1,S2,S3 process
    
    classDef db fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    class DB1,DB2,DB3 db
    
    classDef user fill:#fff3e0,stroke:#e65100,stroke-width:2px
    class SU user
```