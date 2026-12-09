# SchoolDekho

SchoolDekho is a full-stack school discovery and management platform built for two audiences:

- Parents who want to find, explore, and compare schools nearby
- School admins who want to manage school profiles, photos, reviews, and analytics

The repository is split into a React + Vite frontend in `client/` and an Express + MongoDB backend in `server/`.

## Project Description in Details

SchoolDekho brings school discovery and school-profile management together in one web application. Parents can locate schools using nearby search, refine results with practical filters, explore locations on a map, compare options, and use profiles and parent reviews to make informed choices.

School administrators have a separate, role-protected workspace to create and maintain their school profile, manage photos, respond to reviews, and track profile engagement. The React frontend communicates with an Express API backed by MongoDB, with authentication and authorization separating parent and administrator capabilities.

## Problem Statement and Proposed Solution

Finding and evaluating schools can require parents to consult scattered listings and school websites, making it difficult to compare location, fees, facilities, and community feedback in one place. Schools also need a straightforward way to keep their information current and engage with prospective families.

SchoolDekho addresses these needs with a centralized discovery platform: parents can search, filter, map, compare, and review schools, while school administrators can manage their profiles and view engagement analytics. This provides a shared source of school information while giving each user role the tools relevant to them.

## Key Features and Technologies

### Parent experience

- Search nearby schools using geolocation
- Filter by school type, board, rating, radius, and facilities
- Browse schools on an interactive map
- View detailed school profiles with photos, fees, facilities, contact info, virtual tours, and location details
- Compare up to 3 schools side by side
- Submit one review per school as a parent user

### School admin experience

- Register and log in as a `school-admin`
- Create a school profile if none is linked yet
- Edit school details, fees, facilities, contact info, and virtual tour URL
- Upload and delete school photos through Cloudinary
- Read parent reviews and publish admin responses
- View analytics for profile views, ratings, reviews, and monthly review trends

### Platform and UX features

- JWT-based authentication with role-aware route protection
- Refresh token stored in HTTP-only cookies
- Rate limiting and retry handling
- SEO metadata with `react-helmet-async`
- Lazy-loaded routes, skeleton states, and error boundaries
- Deployment guides for Render and Vercel already included in the repo

### Frontend

- React 19
- TypeScript
- Vite
- Tailwind CSS
- React Router
- Axios
- React Hot Toast
- Google Maps via `@react-google-maps/api`
- Recharts

### Backend technologies

- Node.js
- Express 5
- MongoDB + Mongoose
- JWT authentication
- bcrypt password hashing
- Cloudinary image storage
- Multer uploads
- Helmet, CORS, Morgan, Cookie Parser

## Project Structure

```text
SchoolDekho/
|- client/      # React frontend
|- server/      # Express API
|- DEPLOY_RENDER.md
|- DEPLOY_VERCEL.md
|- DEPLOYMENT_CHECKLIST.md
|- PRODUCTION_FEATURES.md
```

## Core Routes

### Frontend pages

- `/` home page
- `/search` nearby school search
- `/map` map explorer
- `/school/:id` school profile
- `/compare` comparison page
- `/login` and `/register`
- `/dashboard` user dashboard
- `/settings` account settings
- `/admin/dashboard` admin school creation flow
- `/admin/dashboard/:schoolId` admin management dashboard

### Backend API

- `GET /api/health`
- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/logout`
- `GET /api/auth/me`
- `GET /api/auth/admin-info`
- `GET /api/schools`
- `GET /api/schools/nearby`
- `GET /api/schools/:id`
- `POST /api/schools`
- `PUT /api/schools/:id`
- `POST /api/schools/:id/upload`
- `DELETE /api/schools/:id/photos/:photoUrl`
- `GET /api/schools/:id/reviews`
- `POST /api/schools/:id/reviews/:reviewId/respond`
- `POST /api/schools/:id/view-increment`
- `GET /api/schools/:id/analytics`
- `POST /api/reviews`
- `GET /api/reviews/school/:schoolId`
- `DELETE /api/reviews/:id`

## Local Development

### Prerequisites

- Node.js 18+ recommended
- npm
- MongoDB Atlas or local MongoDB
- Cloudinary account for photo uploads
- Google Maps API key for frontend maps

### 1. Install dependencies

Frontend:

```bash
cd client
npm install
```

Backend:

```bash
cd server
npm install
```

### 2. Configure environment variables

Create local env files from the examples:

```bash
client/.env
server/.env
```

#### Client env

```env
VITE_API_URL=http://localhost:5000
VITE_GOOGLE_MAPS_KEY=your_google_maps_api_key_here
VITE_SITE_URL=http://localhost:5173
VITE_APP_ENV=development
```

Notes:

- `VITE_API_URL` can be a backend origin like `http://localhost:5000`; the client will automatically append `/api`
- You can also set it directly to a full `/api` URL

#### Server env

```env
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb://localhost:27017/school_finder
JWT_SECRET=replace_with_a_strong_secret
CLIENT_ORIGIN=http://localhost:5173
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

### 3. Start the backend

```bash
cd server
npm run dev
```

The API will run on `http://localhost:5000`.

### 4. Start the frontend

```bash
cd client
npm run dev
```

The app will run on `http://localhost:5173`.

## Available Scripts

### Client

```bash
npm run dev
npm run build
npm run lint
npm run preview
```

### Server

```bash
npm run dev
npm start
npm run lint
```

## Data Model Summary

### User

- `name`
- `email`
- `passwordHash`
- `role` (`parent` or `school-admin`)
- `schoolId` for linked admin accounts

### School

- `name`, `description`, `type`, `board`
- `address`, `location`
- `phone`, `email`, `website`
- `established`
- `fees.min`, `fees.max`
- `facilities`
- `photos`
- `virtualTourUrl`
- `averageRating`, `reviewCount`, `profileViews`

### Review

- `schoolId`
- `userId`
- `rating`
- `title`, `body`, `pros`, `cons`
- optional `adminResponse`

## Authentication Notes

- Access tokens are returned by the API and stored on the client
- Refresh tokens are set as HTTP-only cookies
- Protected routes are enforced both in the frontend and backend
- Parent users can create reviews
- School admins can manage only their own school data

## Deployment

Deployment documentation is already included in the repo:

- [DEPLOY_RENDER.md](./DEPLOY_RENDER.md) for backend deployment
- [DEPLOY_VERCEL.md](./DEPLOY_VERCEL.md) for frontend deployment
- [DEPLOYMENT_CHECKLIST.md](./DEPLOYMENT_CHECKLIST.md) for pre/post deployment checks
- [PRODUCTION_FEATURES.md](./PRODUCTION_FEATURES.md) for implemented production hardening notes

## Current State

- The repository has separate frontend and backend package setups
- There is no root-level combined `npm` script yet
- ESLint is configured for both apps
- Automated tests are not set up yet

## Suggested Next Improvements

- Add seed data for demo schools and users
- Add automated tests for API routes and key frontend flows
- Add a root workspace script for running client and server together
- Add CI for linting and production build validation