# Jobzy · Internship discovery and application tracking

![React 18](https://img.shields.io/badge/React-18-20232A?logo=react) ![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-764ABC?logo=redux&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-356B33?logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-222222?logo=express&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-116149?logo=mongodb&logoColor=white)

Jobzy helps GUC and GIU students find internships and track their applications. Save a listing from the shared AIEF catalog, add a position you found elsewhere, and follow both in the same personal dashboard.

[Open Jobzy on Render](https://jobs-tracker-0ini.onrender.com/) · [Local setup](#local-setup) · [Architecture](#architecture)

## From listing to decision

- **Find an internship.** Filter listings by major, target group, location, work type, compensation, and deadline.
- **Save it once.** Jobzy checks your existing catalog saves against the listing ID or the company and position together.
- **Track the outcome.** Add notes, search your records, and update each application as you submit it, interview, or receive a decision.
- **Review your activity.** The dashboard groups personal records by status and charts the six most recent months with activity. Monthly counts use the date you added each record.

Administrators can publish, edit, and remove catalog listings. Students manage their own application records independently.

## Local setup

You need Node.js, npm, a reachable MongoDB database, and SMTP access for verification emails. The [server manifest](package.json) declares Node.js `17.x`.

### 1. Configure the server

Create `.env` beside [app.js](app.js). Fill in the blank values locally.

```dotenv
# Local server and browser origin
PORT=
CLIENT_URL=

# Private database connection and token configuration
MONGO_URI=
JWT_SECRET=
JWT_LIFETIME=

# Server-side email configuration
SMTP_HOST=
SMTP_PORT=
SMTP_USER=
SMTP_PASS=
EMAIL_FROM=
```

For local use, set `PORT` to `5000` and `CLIENT_URL` to `http://localhost:5000` so verification links return to your app. Choose a JWT lifetime such as `1d`. Keep the database URI, signing secret, and SMTP credentials private.

### 2. Install, build, and start

From the repository root, run

```bash
npm ci
npm --prefix client ci
npm --prefix client run build
npm start
```

Express connects to MongoDB before listening and serves the React build from `client/build`. Rebuild the client after frontend changes to see them through Express.

### 3. Check the workflow

1. Open the [catalog API](http://localhost:5000/api/v1/aief). A fresh database can return an empty list. [Sample listings](aief-data.json) are available separately.
2. Open the [landing page](http://localhost:5000/landing) and register with a university address ending in `guc.edu.eg` or `giu-uni.de`. Follow the verification link before signing in.
3. Add a job manually, change its status, and refresh. Confirm the saved status appears in your tracker and the dashboard counts reflect the change.

## Architecture

```mermaid
flowchart LR
    Client[React and Redux Toolkit] -->|Axios| API[Express API]
    API --> Auth[Account routes]
    API -->|JWT required| Jobs[Personal applications]
    API -->|Admin checks on writes| Catalog[AIEF listings]
    Auth -->|Nodemailer| SMTP[SMTP server]
    Auth --> DB[(MongoDB)]
    Jobs --> DB
    Catalog --> DB
```

| Layer | Implementation |
| --- | --- |
| [Client](client/src/App.js) | React Router handles navigation. Redux Toolkit manages state and Recharts displays application trends. |
| [Accounts](routes/auth.js) | `/api/v1/auth` handles registration, email verification, login, and profile updates. |
| [Applications](controllers/jobs.js) | `/api/v1/jobs` scopes records to the authenticated user. The `/stats` endpoint uses MongoDB aggregation. |
| [Catalog](routes/AIEF.js) | `/api/v1/aief` supports public reads and restricts listing changes to admins. |
| [Persistence](models/) | Mongoose models represent users, personal applications, and shared opportunities. |
