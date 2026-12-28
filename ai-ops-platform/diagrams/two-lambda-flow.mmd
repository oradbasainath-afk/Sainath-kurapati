sequenceDiagram
  autonumber
  participant U as Operator UI
  participant AI as AI Lambda (No VPC)
  participant BR as Amazon Bedrock
  participant DB as DB Lambda (In VPC)
  participant ERP as ERP Database

  U->>AI: POST /ai/generate-sql (natural language question)
  AI->>BR: Generate read-only diagnostic SQL
  BR-->>AI: SQL statement
  AI-->>U: SQL query
  U->>DB: GET /runsql (encoded query)
  DB->>ERP: Execute read-only query (V$SQL / ASH)
  ERP-->>DB: Diagnostic rows
  DB-->>U: Telemetry payload
  U->>AI: POST /ai/explain (question + sql + results)
  AI->>BR: Summarize root cause & remediation
  BR-->>AI: Plain-English diagnosis
  AI-->>U: Rendered results + explanation
