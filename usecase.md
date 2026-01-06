```mermaid
flowchart TD
    subgraph Actors
        A[👤 Student]
        B[👤 Academic Advisor]
        C[👤 System Administrator]
    end

    subgraph PSSG_System ["PSSG System"]
        UC1[User Registration & Authentication]
        UC2[Course Management]
        UC3[Availability Management]
        UC4[Schedule Generation & Optimization]
        UC5[Study Session Tracking & Reporting]
        UC6[Manual Editing & Export]
        UC7[Notifications & Adaptive Rescheduling]
        UC8[View Student Progress & Reports]
        UC9[Administrative & Maintenance Functions]
    end

    A --- UC1
    A --- UC2
    A --- UC3
    A --- UC4
    A --- UC5
    A --- UC6
    A --- UC7
    
    B --- UC8
    
    C --- UC9

    %% Styling
    classDef actor fill:#e1f5fe,stroke:#0277bd,stroke-width:2px
    class A,B,C actor
    
    classDef usecase fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px,shape:round-rect
    class UC1,UC2,UC3,UC4,UC5,UC6,UC7,UC8,UC9 usecase
```