# Render deployment notes

Use these settings on Render:

- Build Command: `npm install && npm run build`
- Start Command: `npm start`

The project also includes `render.yaml` with these commands. If your Render
dashboard still has `node src/server/index.js`, this package includes a small
compatibility entry at `src/server/index.js`, but `npm start` is the preferred
start command.

Set these environment variables in Render dashboard:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY`
- `ADMIN_USER_ID`
- `ADMIN_SECRET`
- `RAZORPAY_KEY_ID`
- `RAZORPAY_KEY_SECRET`
- `SHIPROCKET_EMAIL`
- `SHIPROCKET_PASSWORD`
- `SHIPROCKET_STORE_ID`
- `SMTP_HOST`
- `SMTP_PORT`
- `SMTP_USER`
- `SMTP_PASS`

Keep `VITE_API_URL` blank when frontend and backend are deployed together on this same Render service. If the frontend is hosted somewhere else, set `VITE_API_URL` to this Render service URL before building the frontend.

JSON API links after the Node app is running on the domain:

- `https://divyamayurveda.in/api/products/shiprocket/products`
- `https://divyamayurveda.in/api/products/shiprocket/collections`
- `https://divyamayurveda.in/api/products/shiprocket/collection-products?collection_id=Hair`

If these links show the website HTML instead of JSON, the domain is still
pointing to static hosting. Point the domain to the Render Node service, or use
the Render service URL for the API.
