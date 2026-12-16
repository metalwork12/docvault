# Theat Model of DocVault
This is a web application using the ASP.NET Core framework with an SQLite database where users can upload documents which are then read by AI model called using an Anthropic API key. Each user belongs to one company and can never see another companies documents. There are two roles users and admins, everyone in a company can see documents marked "everyone" and admins can see documents marked "admin".

**Diagram of the data flow**
```mermaid
flowchart LR
    U[User]
    W[Web app]
    D[(SQLite database)]
    F[(File storage)]
    A[AI model]

    U -->|1, 3, 5: login, upload, question| W
    W -->|8: answer| U
    W <-->|2, 4b, 6a: users and document details| D
    W <-->|4a, 6b: document contents| F
    W -->|6c: question and document text| A
    A -->|7: answer| W
```
## What could go wrong
stride

## Counteractions for risks

## Results