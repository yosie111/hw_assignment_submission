# E-Commerce Automation System

End-to-end browser automation system that automates e-commerce purchasing flows (search, add to cart, checkout) with real-time status tracking, oracle-based price validation, and screenshot evidence.

Built with **Playwright**, **Express**, and **React**.

## Architecture

```
React SPA (UI)
    |
Express API (Routes + Validation)
    |
Services (Orchestration + State)
    |
Domain (Product, Cart, Order, Calculator)
    |
Automation (Playwright + Site-Specific Flows)
```

### Design Patterns

| Pattern | Usage |
|---------|-------|
| Factory Functions | Immutable domain objects (`createProduct`, `createCart`, `createOrder`) |
| Object.freeze | Data immutability across all domain entities |
| Aggregate Root | Cart guards business invariants (no duplicates) |
| Observer | Step-by-step status propagation (Automation -> Services -> API -> UI) |
| Fire-and-Forget | Async purchases with polling-based status updates |
| Oracle | Independent price/tax verification against site values |
| Strategy | Product selection policies (CHEAPEST / FIRST) |
| Facade | Services layer hides automation complexity |
| Gatekeeper | Fail-fast input validation at domain boundaries |

## Supported Sites

- **Saucedemo** (https://www.saucedemo.com) - fully implemented
- **Amazon** (https://www.amazon.com) - implemented with stealth plugin (anti-bot challenges may apply)

## Prerequisites

- **Node.js** >= 18
- **npm** >= 9

## Installation

```bash
# Clone the repository
git clone <repo-url>
cd hw_assignment

# Install server dependencies
npm install

# Install client dependencies
npm install --prefix client

# Copy environment config
cp .env.example .env
```

## Configuration

Create a `.env` file based on `.env.example`:

```env
BASE_URL=https://www.saucedemo.com
SITE_USERNAME=standard_user
SITE_PASSWORD=secret_sauce
HEADLESS=true
SCREENSHOTS_DIR=./screenshots
PORT=3000
TAX_RATE=0
```

## Running

```bash
# Run both server and client (recommended)
npm run dev

# Run server only (Express API on port 8000)
npm run server

# Run client only (React on port 3000)
npm run client

# Run E2E demo script
npm run demo
```

After starting, open http://localhost:3000 in the browser.

## API Endpoints

### POST /api/search

Search for products on a supported site.

**Request:**
```json
{
  "site": "saucedemo",
  "query": "",
  "filters": { "maxPrice": 50 }
}
```

**Response (200):**
```json
{
  "requestId": "uuid",
  "products": [
    {
      "id": "...",
      "title": "...",
      "price": 29.99,
      "currency": "USD",
      "imageUrl": "...",
      "calc": { "subtotal": 29.99, "tax": 0, "total": 29.99 }
    }
  ]
}
```

### POST /api/purchase

Initiate an asynchronous purchase (fire-and-forget).

**Request:**
```json
{
  "site": "saucedemo",
  "product": { "id": "...", "title": "...", "price": 29.99 },
  "shipping": { "firstName": "Test", "lastName": "User", "postalCode": "12345" }
}
```

**Response (202):**
```json
{
  "requestId": "uuid",
  "message": "Purchase initiated. Poll /api/status/uuid for updates.",
  "statusUrl": "/api/status/uuid"
}
```

### GET /api/status/:requestId

Poll purchase progress and results.

**Response (200):**
```json
{
  "requestId": "uuid",
  "status": "completed",
  "currentStep": "Checkout",
  "steps": [
    { "step": "Login", "status": "success", "durationMs": 1234 },
    { "step": "AddToCart", "status": "success", "durationMs": 567 }
  ],
  "result": {
    "status": "completed",
    "confirmText": "Order confirmed",
    "screenshots": ["path/to/screenshot.png"],
    "cartValidation": {
      "match": true,
      "breakdown": { "subtotal": 29.99, "tax": 0, "total": 29.99 },
      "site": { "subtotal": 29.99, "tax": 0, "total": 29.99 }
    }
  }
}
```

## Testing

```bash
# Run all tests
npm test

# Run unit tests only
npm run test:unit

# Run tests in watch mode
npm run test:watch
```

**Test coverage:** 115+ tests across all layers (domain, services, API routes, utilities, tax).

## Project Structure

```
hw_assignment/
├── src/
│   ├── app.js                    # Entry point
│   ├── api/
│   │   ├── server.js             # Express setup (helmet, cors, morgan)
│   │   ├── routes/               # search, purchase, status routes
│   │   └── middleware/            # error handler, Zod validators
│   ├── automation/
│   │   ├── index.js              # Public API: search() & purchase()
│   │   ├── config.js             # Environment & timeout configuration
│   │   ├── browser/              # Playwright browser factory & manager
│   │   ├── utils/                # stepLogger, retry, normalizePrice, screenshot
│   │   ├── policies/             # Product selection strategies
│   │   └── sites/
│   │       ├── saucedemo/        # Selectors, flows (login, search, cart, checkout), parsers
│   │       └── amazon/           # Selectors, flows, parsers (with stealth)
│   ├── domain/                   # Product, Cart, CartCalculator, Order, OrderResult
│   ├── services/                 # searchService, purchaseService, statusStore
│   └── tax/                      # taxEngine, taxPolicies, geoResolver
├── client/
│   └── src/
│       ├── App.js                # React Router (3 pages)
│       ├── api/client.js         # Axios API wrapper
│       ├── pages/                # SearchPage, PurchasePage, ResultPage
│       ├── components/           # SearchForm, ProductCard, ShippingForm, StatusDisplay, etc.
│       └── hooks/usePolling.js   # Status polling hook
├── tests/                        # Jest test suites (unit, domain, services, API, tax)
├── scripts/                      # Demo & debug scripts
└── screenshots/                  # Automation screenshot output
```

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Browser Automation | Playwright, playwright-extra (stealth) |
| Backend | Express, Helmet, Morgan, Zod, Pino |
| Frontend | React 18, React Router, Axios |
| Testing | Jest, Supertest |
| Utilities | dotenv, uuid, cors |
