# UNTOLD architecture and data-flow diagrams

These diagrams document logical boundaries and intended safeguards. Verify actual migrations, controller mappings and deployment topology before release.

## 1. System context

~~~mermaid
flowchart LR
  U[Member] -->|HTTPS + session + CSRF| FE[React / Vite]
  M[Moderator] -->|HTTPS + moderator session| FE
  FE -->|JSON REST| API[Spring Boot API]
  API --> AUTH[Authentication and authorization]
  API --> PRIV[Private-writing service]
  API --> COMM[Community and moderation]
  AUTH --> DB[(MySQL)]
  PRIV --> ENC[Authenticated encryption]
  ENC --> DB
  COMM --> DB
  API --> OBS[Privacy-safe operational logs]
  KMS[Protected runtime secret store] -. key supplied at runtime .-> ENC
~~~

## 2. Private writing sequence

~~~mermaid
sequenceDiagram
  participant Member
  participant Browser
  participant API
  participant Service
  participant DB
  participant Key as Runtime key source
  Member->>Browser: Create private entry
  Browser->>API: POST private-writing/{void|unsent}
  API->>API: Validate session and CSRF
  API->>Service: Principal plus validated fields
  Service->>Service: Derive owner ID from principal
  Service->>Key: Obtain configured encryption key
  Service->>Service: AES-GCM encrypt title and content
  Service->>DB: Store ciphertext, nonce and owner reference
  DB-->>Service: Persisted record
  Service-->>Browser: Safe response; no key material
~~~

## 3. Community moderation lifecycle

~~~mermaid
stateDiagram-v2
  [*] --> PENDING: Member submits
  PENDING --> APPROVED: Moderator approves
  PENDING --> REJECTED: Moderator rejects
  APPROVED --> UNDER_REVIEW: Valid report received
  UNDER_REVIEW --> APPROVED: Moderator retains
  UNDER_REVIEW --> REMOVED: Moderator removes
  REJECTED --> [*]
  REMOVED --> [*]
~~~

> UNDER_REVIEW and REMOVED are proposed lifecycle extensions. Confirm implementation before describing them as current API behaviour. The currently documented decision API explicitly supports PENDING, APPROVE and REJECT.

## 4. Logical entity relationship overview

~~~mermaid
erDiagram
  USERS ||--o{ PRIVATE_WRITINGS : owns
  USERS ||--o{ COMMUNITY_POSTS : submits
  COMMUNITY_POSTS ||--o{ REPORTS : receives
  USERS ||--o{ REPORTS : files
  USERS ||--o{ BLOCKS : creates
  USERS ||--o{ MODERATION_AUDIT : performs
  COMMUNITY_POSTS ||--o{ MODERATION_AUDIT : decision_target
  USERS {
    bigint id PK
    varchar email
    varchar password_hash
    varchar role
  }
  PRIVATE_WRITINGS {
    bigint id PK
    bigint user_id FK
    varchar type
    text encrypted_title
    text encrypted_content
  }
  COMMUNITY_POSTS {
    bigint id PK
    bigint user_id FK
    text body
    varchar status
  }
  REPORTS {
    bigint id PK
    bigint post_id FK
    bigint reporter_id FK
    varchar reason
    varchar status
  }
  BLOCKS {
    bigint id PK
    bigint blocker_id FK
    bigint blocked_user_id FK
  }
  MODERATION_AUDIT {
    bigint id PK
    bigint moderator_id FK
    bigint post_id FK
    varchar decision
  }
~~~

**Important:** conceptual ER diagram only. Verify exact table names, columns, types, keys and cardinalities against migrations V1–V5 before treating it as a physical schema. It intentionally does not invent exact DDL.

## 5. Data classification and flow
| Classification | Examples | Allowed path | Prohibited path |
|---|---|---|---|
| Secret | Encryption keys, session secrets | Protected runtime secret store | Git, browser bundle, logs |
| Private | VOID and UNSENT content | Owner-authenticated API; encrypted storage | Public feed, analytics, moderator queue |
| Account | Email, password hash, role | Auth service and restricted DB | Public profile unless designed |
| Pending community | Unapproved story and reports | Submission API and authorized moderation queue | Public feed |
| Approved community | Published story | Approved-only community feed | Private-writing store |
| Operational | Health, error and security events | Redacted logs and monitoring | Raw personal content or tokens |

## 6. Authorization rules
- A private-writing record ID is never proof of ownership.
- Owner identity comes from authenticated server-side principal.
- Moderator role grants moderation endpoint access only; it does not grant journal access.
- Public feed must filter to APPROVED and apply block rules.
- Client-side route guards are presentation controls; server authorization is authoritative.
