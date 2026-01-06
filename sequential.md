```mermaid
sequenceDiagram
    participant Student
    participant PSSG as PSSG System
    participant Advisor as Academic Advisor
    participant Module1
    participant Module2
    participant Module3
    participant Module4
    
    Note over Student,PSSG: Phase 1: Setup
    Student->>PSSG: Register Account
    PSSG-->>Student: Confirmation
    
    Student->>PSSG: Add Courses & Availability
    PSSG-->>Student: Acknowledgment
    
    Note over Student,PSSG: Phase 2: Schedule Generation
    Student->>PSSG: Request Schedule Generation
    PSSG->>Module1: Generate Optimal Schedule
    Module1-->>PSSG: Complete Optimal Schedule
    
    PSSG->>Module2: Format Schedule
    Module2-->>PSSG: Provide Generated Schedule
    
    Note over PSSG,Advisor: Phase 3: Advisor Review
    PSSG->>Module3: Notify Advisor
    Module3->>Advisor: Notify Advisor of Student Schedule
    
    Advisor->>Module4: Review Schedule
    Module4-->>Advisor: Display for Approval
    
    Advisor->>Module4: Approve or Suggest Adjustments
    Module4->>PSSG: Send Adjustments
    
    PSSG-->>Student: Updated Schedule
```