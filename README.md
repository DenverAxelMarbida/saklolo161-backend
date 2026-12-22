# Saklolo 161: Backend

The API behind **Saklolo 161**, an emergency reporting and dispatch system built as a capstone project for Marikina City. Citizens report incidents from a mobile app, dispatchers act on them from a web dashboard, and this Node.js/Express service connects the two.

## The system

| Repository | Role |
|---|---|
| **saklolo161-backend** (this one) | REST API, authentication, SMS and external data |
| [saklolo161-web](https://github.com/DenverAxelMarbida/saklolo161-web) | Dispatcher dashboard |
| [saklolo161-mobile](https://github.com/DenverAxelMarbida/saklolo161-mobile) | Citizen reporting app |

```mermaid
flowchart LR
  M[Mobile app] --> API[Express API]
  W[Web dashboard] --> API
  API --> F[(Firebase RTDB, Auth, Storage)]
  API --> MB[Mapbox]
  API --> SMS[TextBee SMS]
  API --> R[PAGASA river feed]
```

## What it does

- Accepts incident reports (medical, fire, flood, crime) with location and photo or video evidence
- Reverse-geocodes coordinates and returns driving routes through Mapbox
- Moves each incident through `Pending`, `Dispatched`, `En Route` and `Resolved`
- Texts the citizen when the report is received and when it is resolved
- Gives staff agency-scoped access, with admin-only management of users, stations and units
- Rate-limits the public endpoints

## Tech stack

Node.js, Express, Firebase (Realtime Database, Authentication, Storage), Mapbox, TextBee, Vitest and Supertest, GitHub Actions.

## Run locally

The service is in the [`saklolo161-backend/`](saklolo161-backend) folder. It needs Node 20 or newer and your own Firebase project.

```bash
cd saklolo161-backend
npm install
cp .env.example .env   # then fill in your values
npm run dev            # http://localhost:5000
```

The full data contract, endpoint reference and environment variables are in the [service README](saklolo161-backend/README.md).

## Tests

```bash
cd saklolo161-backend
npm test
```

The contract tests need Firebase credentials. GitHub Actions runs them with repository secrets.

## Team and my role

I was Lead Full-Stack Developer and Project Manager. Contributors: [@DenverAxelMarbida](https://github.com/DenverAxelMarbida), [@Dokja51-49](https://github.com/Dokja51-49), [@XTiaaaaan](https://github.com/XTiaaaaan).
