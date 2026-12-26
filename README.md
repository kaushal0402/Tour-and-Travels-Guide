# Tour and Travels Guide

Tour and Travels Guide is a MERN application for planning trips across India. A traveler can compare destinations, explore attractions on a map, build a day-by-day itinerary, and book a package. Administrators manage the travel catalog and monitor bookings from a separate dashboard.

## Features

- **Destination search** filters places by text, category, budget, and rating. Destination pages include maps, nearby hotels, local food, and reviews.
- **Trip planning** lets travelers edit daily activities, estimate costs, and save itineraries to their account.
- **Travel assistance** generates plans with Gemini when configured. If the key is missing or a request fails, the planner uses MongoDB data. The chat assistant answers common travel questions using local recommendations.
- **Package bookings** include itinerary details, traveler information, and a simulated payment flow. The demo does not charge a card.
- **Traveler accounts** keep favorites, bookings, itineraries, and profile settings together.
- **Administration** includes booking status updates, destination and package management, user access controls, review moderation, and revenue summaries.

## Technology

| Layer | Tools |
| --- | --- |
| Web application | React 18, Vite, React Router, Axios |
| Interface | Tailwind CSS, Framer Motion, Lucide React |
| Maps | Leaflet, React Leaflet, OpenStreetMap |
| API | Node.js, Express, JSON Web Tokens, bcryptjs |
| Database | MongoDB, Mongoose |
| Optional itinerary generation | Google Generative AI SDK for Gemini |

## Project structure

```text
Tour-and-Travels-Guide/
├── client/
│   ├── src/
│   │   ├── components/     Shared interface, maps, chat, and booking forms
│   │   ├── context/        Authentication and favorites
│   │   ├── pages/          Traveler pages and admin dashboard
│   │   ├── services/       Axios client for /api
│   │   ├── App.jsx         Page routes and layout
│   │   └── main.jsx        React entry point
│   ├── vite.config.js      Development server and API proxy
│   └── package.json
├── server/
│   ├── config/             MongoDB connection
│   ├── controllers/        Request handlers
│   ├── middleware/         Authentication, roles, and error handling
│   ├── models/             Mongoose schemas
│   ├── routes/             Express endpoints
│   ├── seed/               Sample destinations, packages, and accounts
│   ├── .env.example        Configuration template
│   ├── server.js           Express entry point
│   └── package.json
├── .gitignore
└── README.md
```

## Run locally in VS Code

Install Git, Node.js with npm, and either a local MongoDB server or access to a MongoDB Atlas development database. Use Node.js 18 or later. The commands below use PowerShell.

### 1. Clone and install

```powershell
git clone https://github.com/kaushal0402/Tour-and-Travels-Guide.git
Set-Location Tour-and-Travels-Guide
code .
```

Open **Terminal → New Terminal** in VS Code. Run these commands from the project root.

```powershell
npm ci --prefix server
npm ci --prefix client
Copy-Item server/.env.example server/.env
```

Copy the template only on first setup. If `server/.env` already exists, keep your local settings.

### 2. Configure the environment

Edit `server/.env` locally. The [environment template](server/.env.example) lists the settings used by the API.

| Variable | How to set it |
| --- | --- |
| `PORT` | Use `5000` to match the Vite development proxy. |
| `NODE_ENV` | Use `development` for local work. |
| `MONGODB_URI` | Use the local URL in the template or an Atlas connection string with a dedicated database name. |
| `JWT_SECRET` | Generate a private signing secret using the command below. |
| `SEED_ADMIN_PASSWORD` | Choose a unique password for the sample administrator before the first seed. |
| `SEED_USER_PASSWORD` | Choose a different password for the sample traveler before the first seed. |
| `LLM_API_KEY` | Optionally enter a Gemini API key. Leave it blank to use database recommendations. |

Generate a signing secret and paste the output into `JWT_SECRET`.

```powershell
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

Keep passwords, signing secrets, and API keys in the server environment. Vite exposes `VITE_*` values to the browser. No client environment file is required. The optional `VITE_ADMIN_DEMO_HINT` is public display text and must never contain a real password.

> [!WARNING]
> Use a dedicated development database. When the destinations collection is empty, the API automatically runs the seed script. The script clears users, destinations, packages, hotels, blogs, categories, reviews, and bookings before inserting sample data. Running `npm run seed` in `server/` manually performs the same reset, even on a populated database.

### 3. Start the backend

Start MongoDB if you are using a local instance. In the first VS Code terminal, run the following from the project root.

```powershell
Set-Location server
npm start
```

Wait for the MongoDB connection message. Check [API health](http://localhost:5000/api/health) and [destination data](http://localhost:5000/api/destinations?limit=1). The health endpoint checks the Express server. The destinations endpoint also checks database access.

### 4. Start the frontend

Open a second terminal at the project root and leave the API running.

```powershell
Set-Location client
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Vite forwards requests under `/api` to `http://localhost:5000`. If you change the API port, update the proxy target in [client/vite.config.js](client/vite.config.js).

### 5. Explore the app

- Open [Destinations](http://localhost:3000/destinations) to filter places, then try the [Trip Planner](http://localhost:3000/trip-planner).
- [Register](http://localhost:3000/register) to save a trip or book a package.
- On a freshly seeded database, use [Admin Login](http://localhost:3000/admin/login) with `admin@tourguide.com` and the password you assigned to `SEED_ADMIN_PASSWORD`. Changing the environment variable later does not update an existing account.

To build the frontend, run `npm run build` in `client/`. Vite writes the static files to `client/dist/`. A deployed frontend needs a server or reverse proxy that routes `/api` requests to Express.

## Future enhancements

- Add automated tests for registration, bookings, itinerary changes, and administrator permissions.
- Integrate a payment provider with server-side confirmation and refund handling.
- Add weather forecasts to the itinerary view.
- Send booking confirmations with downloadable travel vouchers.
