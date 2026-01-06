```mermaid
flowchart TD
    A[Student User] -->|Registration, Login<br>Courses, Availability, Study Tracking| P[PSSG System]
    P -->|Generated Schedule<br>Reports, Notifications| A
    
    B[Academic Advisor] -->|Performance Summaries| P
    
    C[System Administrator] -->|Manage Users, Monitor System| P
    P -->|System Logs, Alerts| C
    
    P -->|Export Schedule .ics| D[External Calendar Service]
    D -->|Sync Confirmation| P
    
    P -->|Send Emails & Alerts| E[Email / Notification Service]
```