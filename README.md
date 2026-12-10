![Fundraising campaigns with card donations, built by Claude Code on Elements: a campaign page for a community garden greenhouse with its cover photo, a progress bar at 93% of the goal, the donor count, and a live wall of recent donations with messages.](https://elements.dev/demos/01a0f443-f318-7f44-aa1b-ecda51aa76f5/poster?v=78cc5d0cc062)

# Fundraising campaigns with card donations, built by Claude Code on Elements

> Raisemeter is a full-stack app built with Claude Code on Elements.

Campaigns with a story, cover photo and live progress bar, card donations on a donor wall, emailed receipts, and updates to donors.

Use this demo as inspiration, or as the starting point for your own app. Your agent creates a new app with this one as the scaffold, and you prompt it to add whatever features you want. The [demo page](https://elements.dev/demos/01a0f443-f318-7f44-aa1b-ecda51aa76f5) has the prompt that built this app.

## Run it on your machine

Use a terminal or VS Code. Both end with your own copy of this app running.

### Terminal

Paste this into a terminal. It installs Elements, creates your copy of this app and starts it.

macOS and Linux:

```bash
curl -fsSL "https://elements.dev/install?create=raisemeter&scaffold=demo-raisemeter" | sh
```

Windows, in PowerShell:

```powershell
irm "https://elements.dev/install.ps1?create=raisemeter&scaffold=demo-raisemeter" | iex
```

If Elements is already installed:

```bash
elements create raisemeter -scaffold=elementscode/demo-raisemeter
cd raisemeter
elements start
```

### VS Code

**1. Install Elements.** In VS Code, choose Terminal › New Terminal from the menu, paste the command for your system and press Enter.

macOS and Linux:

```bash
curl -fsSL https://elements.dev/install | sh
```

Windows:

```powershell
irm https://elements.dev/install.ps1 | iex
```

**2. Create your copy of this app.** Still in VS Code, open the command palette (Shift+Command+P on a Mac, Ctrl+Shift+P on Windows and Linux), type `new app`, select **Elements: New App** and press Enter. Paste this into the name box and press Enter:

```text
raisemeter -scaffold=elementscode/demo-raisemeter
```

Your copy of this app opens in VS Code with a terminal and Claude Code on the left.

**3. Start your app.** Paste this into that VS Code terminal and press Enter:

```bash
elements start
```

Your app opens in VS Code's browser.

The [getting started guide](https://elements.dev/start) shows each step with screenshots. Need help? Write to hello@elements.dev.

## Payments

Without a Stripe key, donations run through the app's built-in test checkout:
the Donate button opens a checkout page in the app with the gift, the total
and a Pay button, and paying records the gift through the same code a Stripe
payment uses, so the meter, the donor wall and the emailed receipt all work.
No card is charged.

For real Stripe Checkout, add a Stripe secret key. Sandbox keys are free: sign
up at dashboard.stripe.com/register, copy the secret key from Developers, API
keys, and set it in `config/env/development.env`:

```text
STRIPE_SECRET_KEY=
```

The same Donate button then goes to Stripe. In development a donation is
recorded when Stripe sends the donor back, so no webhook is needed.
Production requires the key: the build fails without it and the app refuses to
start with it empty. It registers its own Stripe webhook the first time a donor
starts a checkout.

## How it's built

Raisemeter needed campaign pages with a story and a cover photo, card donations, a progress bar and donor wall that move as gifts arrive, emailed receipts and updates to donors. Each of those is a part of Elements, so the agent spent its 17 minutes on the campaigns themselves.

- **A live meter and donor wall.** Donations are a LiveTable, one view per campaign. When a gift is recorded, every open campaign page moves its progress bar and adds the donor's name and message to the wall, and the donor's email stays on the server.

- **Donations by card.** A donor picks an amount and pays through Stripe. The gift is recorded when the donor returns and again when Stripe's webhook arrives, once either way. Until a Stripe key is added, an in-app test checkout stands in and records the gift the same way, and in production the app registers its own webhook on the first checkout.

- **Cover photos and stories.** An organizer uploads a cover photo straight from the campaign form and it is stored in the database. Stories and updates are written in Markdown.

- **Background work.** A job emails each donor a receipt once the gift is saved, and another sends an organizer's update to every donor as their own email.

- **Server calls as function calls.** Donating, creating a campaign, posting an update and searching call server functions straight from the page with `@rpc`.

- **Data and roles from SQL.** Migrations define the site and seed two organizers, four campaigns at different stages, their donations and updates. Sessions keep each campaign's dashboard and its donations export with its organizer.

## Why Elements

Elements is an integrated full-stack app framework and a project server. The project server checks the agent's work as it builds: it type-checks the server and browser code, analyzes the program, applies migrations and runs the tests, then reports the results to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
