```mermaid
flowchart TD
 A[Customer submits return] --> B[System validates order and policy]
 B --> C{Eligible?}
 C -- No --> D[Show reason and notify customer]
 C -- Yes --> E[Agent review and approval]
 E --> F[Courier pickup or drop-off]
 F --> G[Warehouse inspection]
 G --> H{Inspection passed?}
 H -- No --> I[Exception queue and manual resolution]
 H -- Yes --> J[Finance processes refund]
 J --> K{Refund successful?}
 K -- No --> L[Refund failure exception queue]
 K -- Yes --> M[Notify customer and close return]
```