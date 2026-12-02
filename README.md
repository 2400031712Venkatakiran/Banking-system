# Banking System API

A Python banking-domain learning project that combines account-management classes with a small FastAPI interface.

## Overview

The code models customers, accounts, deposits, withdrawals, transactions, account balances, savings/current account rules, and transfers. The API layer in `app/app.py` exposes routes over the in-memory bank manager.

## Technologies

- Python
- FastAPI
- Pydantic
- Object-oriented programming

## Project structure

```text
.
├── app/
│   ├── app.py       # FastAPI routes
│   ├── main.py      # Banking domain model and manager
│   └── schema.py    # Request models
└── run.py
```

## API routes present in the source

| Method | Path | Purpose |
|---|---|---|
| POST | `/register_customer` | Register a customer |
| POST | `/create_savings_account` | Create a savings account |
| POST | `/create_current_account` | Create a current account |
| POST | `/deposit` | Deposit funds |
| POST | `/withdraw` | Withdraw funds |
| GET | `/Show_Account` | Retrieve account details |
| GET | `/Show_Transactions` | Retrieve transaction history |
| POST | `/TransferMoney` | Request a transfer |

Check the request schemas and service methods before relying on these endpoints; the current API and domain method signatures contain inconsistencies that need to be corrected.

## Setup and execution

The repository does not currently include a dependency manifest. Install FastAPI and Uvicorn in a Python 3 virtual environment, then inspect `run.py` for the configured application import and server command.

## Current limitations

- The domain manager stores data in memory.
- Automated tests and dependency pinning are not present at the repository root.
- Review API parameter ordering and Pydantic fields; some route calls do not align with their underlying method signatures.
- This is a learning project, not a production banking service.

## Suggested next steps

- Correct the API/domain method contracts and request schemas.
- Add positive-amount validation and transaction consistency checks.
- Add tests for transfers, balance constraints, and account lookups.
- Add a dependency manifest and clear run instructions.

## Learning outcomes

Domain modelling, abstract account types, transaction records, request validation, and exposing Python logic through FastAPI.