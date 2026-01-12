# Ekart Backend

A simple Express.js backend for an e-commerce-like application. This repository provides routes for user management, product operations, and admin functionality, plus middleware for access control and logging.

## Project structure

- `index.js` - Application entry point
- `routes/` - Route modules: `admin.js`, `global.js`, `product.js`, `user.js`
- `models/` - Data models: `User.js`, `Product.js`, `Requests.js`, `internalLogger.js`
- `middleware/` - Middleware: `adminAccess.js`, `superAccess.js`, `userAccess.js`, `apiUsage.js`, `logger.js`
- `package.json` - Project metadata and dependencies

## Requirements

- Node.js (14+ recommended)
- npm (or yarn)

## Setup

1. Install dependencies:

```powershell
npm install
```

2. Create environment variables. The app expects common variables such as:

- `PORT` - port to run the server (default: 3000)
- `DATABASE_URL` or other DB connection variables (if used)
- Any JWT secret or session secret the app uses (e.g. `JWT_SECRET`)

You can create a `.env` file in the project root and use a library like `dotenv` if not already configured in the project.

## Run

Start the server in development:

```powershell
npm start
```

Or with nodemon (if installed):

```powershell
npx nodemon index.js
```

## API Overview

Note: This is a high-level summary — review the route files in `routes/` for exact paths and payloads.

- `routes/user.js` - User registration, login, profile
- `routes/product.js` - Product listing, create, update, delete
- `routes/admin.js` - Admin-only routes for approvals and management
- `routes/global.js` - Public/global endpoints

## Middleware

The `middleware/` folder contains:

- `adminAccess.js` - Checks admin privileges
- `superAccess.js` - Checks super-admin privileges
- `userAccess.js` - Verifies authenticated users
- `logger.js` - Request logging
- `apiUsage.js` - Tracks API usage or rate-limiting

## Models

Models in `models/` are used to represent users, products, requests, and internal logging. Inspect the files for fields and helper methods.

## Development

- Implement env vars via `.env` and `dotenv`.
- Add tests and CI when ready.

## Troubleshooting

- "Port already in use" — change `PORT` env var.
- Missing environment variables — create `.env` and restart server.
- Database connection errors — verify DB URL and connectivity.

## Contributing

Open issues or create pull requests. Follow the repository's coding and commit standards.

## License

Add a license file (e.g., `LICENSE`) if you want to make this project open source.

---

If you'd like, I can expand the README with exact API endpoint docs extracted from the route files, example requests, or add a `.env.example` file. Which would you prefer next?
