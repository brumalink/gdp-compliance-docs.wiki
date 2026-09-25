# Document change process

Summary of SOP-QA-01 (the SOP is the binding version).

```mermaid
flowchart LR
    idea["Change needed"] --> issue["Issue:<br/>change request"]
    issue --> branch["Branch + edit<br/>(header, revision history)"]
    branch --> pr["Pull request<br/>(template)"]
    pr --> review{"QA approval<br/>(+ operations for TR/WH)"}
    review -- "changes requested" --> branch
    review -- "approved" --> merge["Merge to main<br/>= effective on header date"]
    merge --> train["Training before<br/>effective date"]
    merge --> tag["Next baseline tag<br/>qms-YYYY.N"]
```

Never force-push, never delete a branch with an open pull request – review comments are part of the record.
