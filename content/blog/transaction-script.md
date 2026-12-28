---
title: "Domain Logic Patterns: Transaction Script"
date: 2026-12-22
draft: true
description: "This article describes the Transaction Script: a simple pattern that organises business logic into procedures, each handling one request and usually calling the database directly."
tags: []
---

## Introduction

There are many ways to structure a codebase, and the right one depends on the situation. We might be building a proof of concept (POC), working on an Minimum Viable Product (MVP) that may not be continued, or we might be a startup that just wants to get things done quickly. In these cases, a good first candidate is the Transaction Script.

Martin Fowler described this pattern in his book *Patterns of Enterprise Application Architecture*:

> <i>Organizes business logic by procedures where each procedure handles a single request from the presentation.</i>

It is usually used for simple use cases, where there is little validation and not much business logic. Scripts usually call the database directly or through a thin database layer. Let's dive into a practical example.

## Example: Points platform

In this series of posts, we will use a points platform as an example, with code samples in Python, Go and TypeScript.

Customers buy points and spend them on reports. For example, an engineer designing a roof truss could use points to pay for a structural calculation report. The points platform doesn't take payments or generate reports itself. It has one job: to keep track of how many points each customer has. Other systems call it when that number needs to change.

We need four facts about it:

* An **account** represents a customer. It has a name and a **balance**, which is the number of points the customer can spend. A new account starts with a balance of 0.
* A **credit** adds points to the balance, for example when a customer buys them.
* A **debit** takes points from the balance, for example when a customer orders a report.
* The balance can never go below zero, so a debit is rejected if the account doesn't have enough points.

The diagram below shows the workflow:

```mermaid
flowchart LR
    P[Payment system] -->|credit| A["Account (balance)"]
    R[Report generator] -->|debit| A
```

### Architecture

Each endpoint calls one transaction script, and the script talks directly to the database:

```mermaid
flowchart TB
    API["REST API / Controller"] --> TS["Transaction script<br/>e.g. debit_points()"] --> DB[(Database)]
```

### 

### Implementation

The full, runnable example is on <a href="https://github.com/devluke88/architecture-patterns-samples/tree/main/01-transaction-script/" target="_blank" rel="noopener noreferrer">GitHub</a>. The snippets below are shortened for readability.

#### Repository structure

{{< tabs >}}
{{< tab "Python" >}}
```text
points_platform_app/
├── pyproject.toml
└── src/
    ├── main.py                 # app entrypoint, HTTP routes
    ├── bootstrap.py            # creates the schema, loads dummy data
    ├── database.py             # thin database layer
    └── actions/                # transaction scripts, one per use case
        ├── create_account.py
        ├── get_account.py
        ├── credit_points.py
        └── debit_points.py
```
{{< /tab >}}
{{< tab "Go" >}}
```text
Go version coming soon.
```
{{< /tab >}}
{{< tab "TypeScript" >}}
```text
TypeScript version coming soon.
```
{{< /tab >}}
{{< /tabs >}}

#### API Layer / Controller

Our entrypoint is `main.py.` Each request is routed to the right transaction script.

{{< tabs >}}
{{< tab "Python" >}}
```python
# src/main.py

# ... other imports omitted for brevity
from src.actions import (
    AccountRequest,
    CreditRequest,
    DebitRequest,
    create_account,
    credit_points,
    debit_points,
    get_account,
)

Db = Annotated[sqlite3.Connection, Depends(get_db)]


@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncGenerator[None]:
    # Runs once on startup: creates the schema and loads dummy data
    bootstrap()
    yield


app = FastAPI(lifespan=lifespan)


@app.post("/v1/accounts/", status_code=201)
def create_account_endpoint(request: AccountRequest, db: Db):
    return create_account(request, db)


@app.get("/v1/accounts/{account_id}")
def get_account_endpoint(account_id: str, db: Db):
    return get_account(account_id, db)


@app.post("/v1/accounts/{account_id}/points/credit")
def credit_points_endpoint(account_id: str, request: CreditRequest, db: Db):
    return credit_points(account_id, request, db)


@app.post("/v1/accounts/{account_id}/points/debit")
def debit_points_endpoint(account_id: str, request: DebitRequest, db: Db):
    return debit_points(account_id, request, db)
```
{{< /tab >}}
{{< tab "Go" >}}
```go
// main.go: coming soon
```
{{< /tab >}}
{{< tab "TypeScript" >}}
```ts
// main.ts: coming soon
```
{{< /tab >}}
{{< /tabs >}}

#### Transaction Script Action

All of our actions live in `src/actions/`, and each one is a transaction script. Let's look at `debit_points`: it validates the request and writes directly to the database, all in one function.

{{< tabs >}}
{{< tab "Python" >}}
```python
# src/actions/debit_points.py


"""Debit Points action"""

import sqlite3
from datetime import UTC, datetime

from fastapi import HTTPException
from pydantic import BaseModel, PositiveInt


class DebitRequest(BaseModel):
    points: PositiveInt


def debit_points(
    account_id: str, request: DebitRequest, db: sqlite3.Connection
) -> dict:
    try:
        # Lock before reading, so the balance can't change between the check and the update.
        db.execute("BEGIN IMMEDIATE")

        row = db.execute(
            "SELECT balance FROM accounts WHERE id = ?", (account_id,)
        ).fetchone()

        if row is None:
            raise HTTPException(status_code=404, detail="Account not found")
        if row["balance"] < request.points:
            raise HTTPException(status_code=409, detail="Not enough points")

        balance = row["balance"] - request.points
        updated_at = datetime.now(UTC).isoformat(timespec="seconds")
        db.execute(
            "UPDATE accounts SET balance = ?, updated_at = ? WHERE id = ?",
            (balance, updated_at, account_id),
        )
        db.commit()
    except Exception:
        db.rollback()
        raise

    return {"account_id": account_id, "balance": balance}
```
{{< /tab >}}
{{< tab "Go" >}}
```go
// debit_points.go coming soon
```
{{< /tab >}}
{{< tab "TypeScript" >}}
```ts
// debit_points.ts: coming soon
```
{{< /tab >}}
{{< /tabs >}}

## Conclusion

This works well when the business logic is simple: validate the input, apply a change, save it. That makes Transaction Script a good fit for a proof of concept, a supporting domain that won't change much, or ETL (Extract, Transform, Load) jobs.

As the code grows, the pattern starts to show its limits. New feature requests and business rules end up as more conditions in each script, and logic gets copied between scripts. At that point, it's worth considering a different pattern.

## Further reading

* **<a href="https://martinfowler.com/books/eaa.html" target="_blank" rel="noopener noreferrer">Patterns of Enterprise Application Architecture</a>** by Martin Fowler. The book that named the pattern. The <a href="https://martinfowler.com/eaaCatalog/transactionScript.html" target="_blank" rel="noopener noreferrer">Transaction Script entry</a> in Fowler's online catalogue gives a short summary.
* **<a href="https://www.oreilly.com/library/view/learning-domain-driven-design/9781098100124/" target="_blank" rel="noopener noreferrer">Learning Domain-Driven Design</a>** by Vlad Khononov. Chapter 5 covers Transaction Script alongside Active Record, and later chapters show which patterns to reach for as business logic gets more complex.
