## System Modeling

### Activity Diagram – APU Snooker Club Website

This Activity Diagram illustrates how visitors navigate
the APU Snooker Club website and interact with its
main features.

```mermaid
flowchart TD
    A([Start]) --> B[Open APU Snooker Club Website]
    B --> C[Display Homepage]
    C --> D{Choose an Action}

    D --> E[Browse Club Information]
    D --> F[View Classes and Timetable]
    D --> G[Access Booking]
    D --> H[View Membership]
    D --> I[Contact or Give Feedback]
    D --> J[Search Website]

    E --> K([End])
    F --> K

    G --> L[Fill in Booking Form]
    L --> M{Required Fields Completed?}
    M -->|No| L
    M -->|Yes| N[Display Demo Confirmation]
    N --> K

    H --> O[Open Registration Form]
    O --> P[Display Demo Confirmation]
    P --> K

    I --> Q[Complete Enquiry or Feedback Form]
    Q --> R[Display Demo Message]
    R --> K

    J --> S[Enter Search Keyword]
    S --> T[Open Matching Webpage]
    T --> K
```
