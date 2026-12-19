# PRIME ESTATE

A React/Vite + Express/Mongoose real estate application with authentication, server-side property search, favorites, inquiries and role-based administration.

## Requirements
Node.js 20.19+ and a running MongoDB instance (local or Atlas).

## Start
1. `cp server/.env.example server/.env` and replace `JWT_SECRET` with a **random secret** (at least 32 characters). Configure `MONGO_URI` and `CLIENT_ORIGIN`.
2. Optionally `cp client/.env.example client/.env`.
3. From the project root run `npm install`, then `npm run install:all`.
4. Run `npm run seed --prefix server` to insert 12 sample listings into an empty database.
5. Run `npm run dev` and open http://localhost:5173.

## Admin setup
Registration always creates ordinary users. To authorize a trusted admin, register an account, then manually update its `role` field to `admin` in MongoDB using a privileged database console. Never expose an admin-registration secret or hardcode credentials. Admins can manage other users' roles through the dashboard.

## API
- POST `/api/auth/register`, POST `/api/auth/login`, GET/PUT `/api/auth/me`
- GET `/api/properties?search=&propertyType=&listingType=&minPrice=&maxPrice=&bedrooms=&sort=priceAsc&page=1&limit=9`
- GET `/api/properties/:id`, POST `/api/properties`, PUT/DELETE `/api/properties/:id` (admin)
- GET `/api/favorites`, POST/DELETE `/api/favorites/:propertyId` (authenticated)
- POST `/api/inquiries`, GET `/api/inquiries` (admin GET)
- GET `/api/users`, GET `/api/users/:id`, PATCH `/api/users/:id/role` (admin)
- GET `/api/stats` (admin), GET `/api/health`

## Important notes
- Photos use external Unsplash URLs and require internet access; images are not uploaded to this server.
- The inquiry form stores messages in MongoDB for admin review. It does not send emails or SMS.
- JWTs are stored in localStorage for this starter; for higher-risk production deployments prefer secure httpOnly cookies with CSRF protection, plus audit logging and email verification.
- Run integration and browser tests against your own MongoDB environment before production deployment.
