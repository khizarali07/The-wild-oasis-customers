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

Set `SUPABASE_URL` and `SUPABASE_KEY` for the server-side Supabase client. `SUPABASE_KEY` must be a server-only secret key; this app uses it from server components and server actions, so never expose it through a `NEXT_PUBLIC_` variable or browser code. Add `NEXTAUTH_SECRET`, `NEXTAUTH_URL`, `AUTH_GOOGLE_ID`, and `AUTH_GOOGLE_SECRET` for NextAuth and Google sign-in. Store these values in `.env.local` for local development and in the Vercel project settings for deployment.

The app expects the `cabins`, `guests`, `bookings`, and `settings` tables. Database access and storage must be configured before booking flows can work.
