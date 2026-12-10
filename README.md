# CellTrack Warranty Backend

The main idea is to create a central system where battery warranty claims can be stored, tracked and updated.

## Dashboard Preview

<img width="1890" height="907" alt="image" src="https://github.com/user-attachments/assets/2a5e8604-6397-414d-96c3-02cc60b53b7a" />

<img width="1815" height="885" alt="image" src="https://github.com/user-attachments/assets/bbbb401f-910f-4a5f-b002-a39f68b364e7" />

## Proposed Technologies

- Node.js
- Express.js
- PostgreSQL
- REST APIs
- Render (initial hosting)

## Main Database Tables

The proposed database contains three main tables:

1. **warranty_claim** – Stores battery claim details such as claim number, serial number, model, city and current status.
2. **staff_user** – Stores employee details, login information and roles.
3. **claim_history** – Maintains a record of claim status changes.

## User Roles

- Warranty Staff – Register claims and send them for inspection.
- Inspector – Check claim details and supporting documents.
- Approver – Approve or reject claims.
- Administrator – Manage staff accounts and permissions.
- Read-only User – View and search claims.

## Claim Status Flow

```text
New
 |
 v
Inspection
 /       \\
Approved  Rejected
```

## Basic Request Flow

```text
Web Browser
     |
     v
Express API
     |
     v
PostgreSQL Database
```

The browser sends requests to the Express API. The API checks permissions, validates the request and communicates with the database.

## Future Improvements

- Document uploads
- Email notifications
- Claim-ageing reports
- CSV export
- Cloud deployment

## Project Status

This repository contains a backend design proposal and a frontend dashboard prototype. The backend implementation is planned as a future step.
