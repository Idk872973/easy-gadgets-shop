# Easy Gadgets — Cloudflare Pages + Pages Functions + D1

## Important: deploy using Git integration or Wrangler
Cloudflare's dashboard drag-and-drop uploader does **not** compile the `functions/` folder. This project includes a backend, so do not use dashboard drag-and-drop for this full-stack version.

This ZIP is prepared for the GitHub → Cloudflare Pages route. `wrangler.toml` is intentionally omitted; configure the D1 binding in the Cloudflare dashboard.

## 1. Upload the project to GitHub (phone-friendly)
1. Extract this ZIP on your device.
2. Create a new GitHub repository (for example `easy-gadgets-shop`).
3. Upload the **contents** of the extracted folder into the repository root. Make sure `index.html`, `admin.html`, `functions/`, `assets/`, `app.js`, and `style.css` are at the root level (do not put the whole project inside an extra nested folder).
4. Commit the files to the `main` branch.

## 2. Connect GitHub to Cloudflare Pages
1. Cloudflare Dashboard → Workers & Pages → Create application → Pages → Connect to Git.
2. Select the GitHub repository you just created.
3. Set Framework preset to `None`.
4. Build command: leave blank.
5. Build output directory: `.`
6. Deploy.

If you already created a Pages project using Direct Upload, create a **new Pages project** for Git integration. Cloudflare does not let a Direct Upload project be converted to Git integration later.

## 3. Create and connect the D1 database
1. Cloudflare Dashboard → Workers & Pages / Storage & databases → D1 → Create database named `easy-gadgets-db`.
2. Open the D1 database Console and execute all SQL from `schema.sql`.
3. Open your Git-connected Pages project → Settings → Functions → D1 database bindings.
4. Add binding name exactly `DB` and select `easy-gadgets-db`.
5. Add the following secrets under Settings → Variables and Secrets:
   - `JWT_SECRET`: long random secret (at least 32 random characters).
   - `BOOTSTRAP_KEY`: separate long random one-time setup key.
6. Redeploy the Pages project after setting bindings and secrets.

## 4. Create the first admin (one time)
Send a POST request to `https://YOUR-SITE.pages.dev/api/setup`.

Headers:
- `Content-Type: application/json`
- `x-bootstrap-key: YOUR_BOOTSTRAP_KEY`

JSON body:
`{"name":"Store Admin","email":"you@example.com","phone":"01XXXXXXXXX","password":"Use-A-Long-Unique-Password-Here"}`

After success, remove `BOOTSTRAP_KEY` from Cloudflare variables and redeploy. Then sign in at `/admin.html`. Keep the admin password and secrets private.

## Included
- Responsive storefront and admin panel.
- Supplied Easy Gadgets logo and matching favicon.
- Customer registration/login, product search/category filter, browser cart, checkout and order history.
- Admin product add/edit/deactivate, dashboard stats and order status management.
- D1 SQL schema and Pages Functions API.

## Payment and production notes
Cash on Delivery and a manual bKash selection are included. Manual bKash is not an automatic payment gateway. Before accepting public orders, add a real payment provider, rate limiting / bot protection (e.g. Turnstile), email/SMS verification, password reset, transactional stock handling, audit logs, image storage, and clear privacy/return/delivery policies. Test with sample products first.

## Sample product
In D1 Console:
`INSERT INTO products(name,category,description,price,stock,image,active,created_at) VALUES ('Wireless Earbuds','Audio','Bluetooth earbuds',1490,10,'',1,datetime('now'));`
