# Entity-Relationship Diagram

Rendered from the schema in [doc 02](../02-database-schema.md). (GitHub renders Mermaid
natively.) Redraw this by hand first — the drawing is the learning.

```mermaid
erDiagram
    User ||--o{ Submission : "makes"
    User ||--o| LeaderboardEntry : "has"
    Problem ||--o{ Submission : "receives"
    Problem ||--o{ TestCase : "has"
    Problem ||--o{ ProblemTag : "tagged by"
    Tag ||--o{ ProblemTag : "applies to"

    User {
        string id PK
        string email UK
        string username UK
        string passwordHash
        string role
        datetime createdAt
    }
    Problem {
        string id PK
        string slug UK
        string title
        string description
        enum difficulty
        int timeLimitMs
        int memLimitMb
    }
    TestCase {
        string id PK
        string problemId FK
        string input
        string expectedOutput
        boolean isSample
        int orderIndex
    }
    Tag {
        string id PK
        string name UK
    }
    ProblemTag {
        string problemId PK,FK
        string tagId PK,FK
    }
    Submission {
        string id PK
        string userId FK
        string problemId FK
        enum language
        string sourceCode
        enum status
        int runtimeMs
        int memoryKb
        datetime createdAt
    }
    LeaderboardEntry {
        string id PK
        string userId FK,UK
        int problemsSolved
        int totalScore
        datetime updatedAt
    }
```

## Submission sequence (the core flow)

```mermaid
sequenceDiagram
    participant U as User (Next.js)
    participant A as API (Express)
    participant Q as Redis (BullMQ)
    participant W as Worker
    participant S as Docker Sandbox
    participant D as PostgreSQL

    U->>A: POST /submissions {problemId, lang, code}
    A->>D: INSERT submission (PENDING)
    A->>Q: enqueue job {submissionId}
    A-->>U: 202 {submissionId, PENDING}
    loop poll until terminal
        U->>A: GET /submissions/:id
        A-->>U: status
    end
    Q->>W: deliver job
    W->>D: load submission + test cases
    W->>D: UPDATE status = RUNNING
    loop each test case
        W->>S: run code (isolated, limited)
        S-->>W: stdout / exit / time / mem
    end
    W->>D: UPDATE status = <verdict>, runtime, memory
    U->>A: GET /submissions/:id
    A-->>U: final verdict
```
