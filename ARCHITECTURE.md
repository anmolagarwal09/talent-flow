# Recruitment workflow

```mermaid
flowchart LR
 A[Candidate records] --> B[Interview tracking]
 B --> C[Offer tracking]
 U[Authorized staff] --> A
 U --> B
 U --> C
 A --> D[(MySQL)]
 B --> D
 C --> D
```

Implemented with Laravel/PHP and MySQL, as documented in the linked project. This diagram summarizes the workflow. Application source is not included in this export.
