# LP Mate V4 — Student Laptop Intelligence

## Run locally
1. Extract the ZIP.
2. Open the `LP-Mate-V4` folder in VS Code.
3. Open `index.html`.
4. Recommended: install the VS Code Live Server extension, right-click `index.html`, choose **Open with Live Server**.

## Main files
- `index.html` — app structure and navigation
- `style.css` — natural ivory, navy, green and blue design; responsive layout
- `script.js` — sample catalogue, filters, comparison, shortlist, recommendation rules, local profile and demo admin

## Included in this prototype
- Separate app screens: overview, smart recommendation, catalogue, compare, shortlist, learning centre, profile, account demo, admin workspace, settings
- Sample laptop catalogue with CPU, RAM, SSD, GPU, display, battery, weight, pros and limitations
- Rule-based recommendations based on stage, purpose, budget and portability
- Search, budget and purpose filters
- Add to shortlist and compare up to three models
- Amazon and Flipkart product search links
- Demo OTP flow (no SMS is sent)
- Local admin add/delete product controls
- Dark/light mode and local browser storage

## Important limitations — before public launch
This is a frontend prototype, not a production shopping/account platform.

### Verified live prices
The sample catalogue prices are illustrative and are NOT live verified. For production, connect a legitimate price/affiliate data provider or retailer API. Respect provider terms, rate limits and attribution. Do not scrape retailer pages in ways that violate their terms. Show `last checked` time, seller, model/SKU and source for every live price.

### Secure accounts and OTP
Never implement real authentication by generating OTPs in browser JavaScript. Use a trusted auth provider or a server-side API. Verify OTP on the server, enforce expiry and attempt limits, protect sessions, and never store passwords or OTP secrets in localStorage.

### Real database and admin
Move catalogue and account data to a backend database. Protect admin routes with server-side roles and permissions. Validate all fields on the server, log admin changes and keep secrets in environment variables.

### Orders and cart
The current shortlist is not a checkout cart. Retailer links open product searches. Actual orders/payment require retailer/affiliate integration and compliant payment handling. Never collect card details directly in this app.

## Suggested production architecture
- Frontend: current three files, later split into maintainable modules if needed
- Backend: Node.js/Express or another supported server framework
- Database: PostgreSQL or managed database
- Authentication: managed auth provider with SMS OTP
- Price data: approved retailer/affiliate API
- Hosting: static frontend hosting + secured backend hosting
- Secrets: environment variables on the server, never in `script.js`

## GitHub publishing
1. Create a repository named `lp-mate`.
2. Upload the three source files and this README.
3. Enable GitHub Pages for a frontend-only demo.
4. Do not publish API keys, passwords, private user information or real OTP secrets.
5. Add a clear note that the displayed sample prices are not live verified.

## Test checklist
- Open every navigation item.
- Search by brand and model.
- Filter by budget and purpose.
- Add two or three laptops to comparison.
- Add and remove shortlist items.
- Save profile and refresh the browser.
- Add and delete an admin demo product.
- Test mobile width and dark mode.
- Verify seller search links open correctly.
