```mermaid
flowchart TD
    SA[System Administrator]
    
    subgraph PSSG_SYSTEM [PSSG System - Level 1]
        M1[1.0 User Registration<br>& Authentication]
        M2[2.0 Course Management]
        M3[3.0 Availability Management]
        M4[4.0 Schedule Generation]
        M5[5.0 Study Tracking<br>& Reporting]
        M6[6.0 Notifications<br>& Rescheduling]
    end
    
    subgraph DATABASES [Databases]
        DB1[User Accounts DB]
        DB2[Courses DB]
        DB3[Availability DB]
        DB4[Generated Schedules DB]
        DB5[Study Logs DB]
        DB6[Notification Log]
    end
    
    M1 <--> DB1
    M2 <--> DB2
    M3 <--> DB3
    M4 <--> DB4
    M5 <--> DB5
    M6 <--> DB6
    
    SA -->|Manages| PSSG_SYSTEM
    
    %% Module connections
    M1 --> M2
    M1 --> M3
    M2 --> M4
    M3 --> M4
    M4 --> M5
    M4 --> M6
    M5 --> M6
```