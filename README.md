# The Wild Oasis Customer App

The customer app lets guests browse cabins, choose dates, create bookings, and manage their account. It uses Supabase for cabins, guests, bookings, and settings. Point it at the same Supabase project used by the employee dashboard so both apps read and update shared records.

## Run locally

Use Node.js 20 or newer.

```bash
npm ci
npm run dev
```

Next.js prints the local URL. Run `npm run build` for a production build and `npm start` to serve it.

## Configuration

Set `SUPABASE_URL` and `SUPABASE_KEY` to the project's URL and public client key. Google sign-in also uses `AUTH_GOOGLE_ID` and `AUTH_GOOGLE_SECRET`. Add the values to `.env.local` for local development and configure them in the deployment environment. Do not put a service-role key in the browser app.

The app expects the `cabins`, `guests`, `bookings`, and `settings` tables. Database access and storage must be configured before booking flows can work.
