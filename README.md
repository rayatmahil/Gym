# IRONFORGE GYM

A responsive gym website with a React/Vite frontend, Express REST API, local MongoDB persistence, secure member authentication, and a role-protected admin console. The equipment photography is from the gym images supplied for this project.

## What’s included

- Home and About pages with responsive navigation, real gym photos, training information, and a single one-month membership for ₹300.
- Member registration and sign-in using bcrypt-hashed passwords and an HTTP-only JWT cookie.
- Member dashboard with membership details. New membership requests start as pending for admin confirmation.
- Admin overview, member search and membership-status management, and an inbox for saved contact messages.
- Input validation, request-size limits, Helmet headers, CORS/origin checks, and API/auth rate limits.

## Run on Windows 11

Install Node.js 20.19 or newer and MongoDB Community Server. Start the MongoDB Windows service (the default local connection is `mongodb://127.0.0.1:27017/ironforge_gym`).

From the project directory, install the packages and create your local configuration:

```powershell
npm install
npm install --prefix backend
npm install --prefix frontend
Copy-Item backend\.env.example backend\.env
```

Edit `backend\.env`. Set `JWT_SECRET` to a new, private random value of at least 32 characters. Set `ADMIN_NAME`, `ADMIN_EMAIL`, and a unique `ADMIN_PASSWORD` of at least 12 characters. Do not commit the `.env` file.

Create the first administrator, then start the site and API:

```powershell
npm run seed:admin
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). The API health check is at [http://localhost:5000/api/health](http://localhost:5000/api/health). The API does not start without a reachable MongoDB instance; its startup error identifies the database connection problem.

For production, configure HTTPS, a private JWT secret, and the correct `CLIENT_ORIGIN`. Secure cookies are enabled automatically when `NODE_ENV=production`.

### Publish online (Render and MongoDB Atlas)

The included `render.yaml` prepares one Render web service to build the React app and serve it alongside the API. The frontend calls `/api` on the same HTTPS origin, so production does not use the local API address or require a separate frontend host.

1. Push this project to a private GitHub repository. Do not upload `backend/.env`, local certificate files, or private keys.
2. Create a MongoDB Atlas database and database user. Set the Atlas network access list to the Render service's outbound IP addresses; do not allow access from every IP address. Keep the Atlas connection string private.
3. In Render, create a Blueprint from the repository and use `render.yaml`. Set `MONGODB_URI` to the Atlas connection string and set `CLIENT_ORIGIN` to the exact HTTPS origin Render assigns to the service (for example, `https://ironforge-gym.onrender.com`). Keep the generated `JWT_SECRET`; do not reuse the local development secret.
4. After the deploy succeeds, open the Render HTTPS URL. Check `/api/health` on that same origin. On Render's free plan, the service may take a short time to wake after inactivity.
5. To create the first administrator, put the Atlas URI and unique `ADMIN_NAME`, `ADMIN_EMAIL`, and strong `ADMIN_PASSWORD` values in your local, gitignored `backend/.env`. Temporarily allow your computer's public IP in the Atlas network access list, run `npm run seed:admin`, then remove that IP entry. Do not add these credentials to `render.yaml` or the repository.

Creating the hosting account, Atlas database, repository, and final public URL requires your own accounts and configuration; the local Wi-Fi URL is not the public deployment URL.

## Local configuration

`backend/.env.example` documents the supported server, database, cookie/JWT, CORS, and initial-admin settings. In local development, the frontend defaults to the API at `http://localhost:5000/api`; production uses the same-origin `/api` path. Set `VITE_API_URL` only when intentionally hosting the frontend and API on different origins.

New accounts do not take payment; an administrator confirms membership status in the dashboard. Replace the sample contact email in the page components with the gym’s monitored address.

The site includes a basic installable PWA shell. For a phone install over mobile data, first deploy the site to an HTTPS address you control, then use Chrome’s **Install app** menu on Android or Safari’s **Share → Add to Home Screen** on iPhone. The cached app shell does not replace the API; member/admin features still need a reachable MongoDB-backed server.

### Secure Android preview on the same Wi-Fi

To give a phone on the same Wi-Fi a trusted HTTPS preview, run `npm run https:setup --prefix frontend`. This creates a private local certificate authority and server key in `%LOCALAPPDATA%\IronforgeGym\certs` (outside the OneDrive project folder), trusts the CA for the current Windows user, and serves the public certificate from the Vite development server only.

Build and start the HTTPS preview:

```powershell
npm run build --prefix frontend
npm run preview --prefix frontend
```

Keep the Vite development server running on port 5173 long enough to download the public CA certificate on Android from `http://<PC-WI-FI-IP>:5173/ironforge-local-ca.crt`. Verify its SHA-256 fingerprint against the value printed by the setup script, then install it as a **CA certificate** in Android security settings. After that, open `https://<PC-WI-FI-IP>:4173/` in Chrome and choose **Install app**. A locally trusted CA can validate certificates on that device; keep the private key in `%LOCALAPPDATA%` and remove the installed CA from the phone and Windows trust store when you no longer need this preview.
