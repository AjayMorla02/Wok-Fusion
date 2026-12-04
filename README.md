# Azure-Wok_fusion
# Wok Fusion

Takeout ordering platform for **Wok Fusion** — combining Indo-Chinese wok dishes with Sri Lankan street food (**Take Out Only**).

## Tech Stack

- **Frontend:** React 19, Vite 8, CSS (`frontend/`)
- **Backend:** Node.js (ESM), Express 4, Nodemailer 9 (`backend/`)
- **Testing & Quality:** Node built-in test runner (`node --test`), ESLint

## Repository Structure

```text
Wok-Fusion/
├── frontend/               # React + Vite customer ordering app
│   ├── public/images/      # Dish and hero photography
│   └── src/
│       ├── components/     # Hero, FoodCard, BentoBoxConfigurator, CartDrawer, CheckoutForm, OrderConfirmation
│       ├── context/        # CartContext state management
│       ├── data/           # Contact details & Bento Box options
│       └── utils/          # Price parsing/formatting & order API client
├── backend/                # Express API & SMTP order mailer
│   ├── server.js           # Express app factory (GET /, POST /order)
│   ├── validateOrder.js    # Request payload validation
│   ├── mailer.js           # Email formatter & Nodemailer transport
│   └── tests/              # Unit & API tests (node --test)
├── Onboarding.md           # Team onboarding, workflows, and roadmap
└── bugs-report.md          # Frontend QA & accessibility bug log
```

## Current Features

- **Menu & Brand UI:** 23 dishes across 8 categories, mobile navigation drawer, and story/contact sections.
- **Custom Bento Box Configurator:** Build-your-own box (Size, Base, Protein, Sauce, Dry Item).
- **Cart & Guest Checkout:** Slide-out cart drawer with quantity controls, subtotal calculation, and form validation.
- **Order Submission & Confirmation:** Express API validates orders, emails the restaurant via SMTP, and displays a 15-minute pickup countdown.

## Local Setup

### Prerequisites

- Node.js LTS & npm
- Git

### 1. Start the Backend (`http://localhost:3001`)

```bash
cd backend
npm install
cp .env.example .env
# Fill in SMTP_* and RESTAURANT_EMAIL in backend/.env
npm run dev
```

Available backend scripts:
- `npm start` — Run API server (`node server.js`)
- `npm run dev` — Run with watch mode (`node --watch server.js`)
- `npm test` — Run backend unit and API tests (`node --test`)

### 2. Start the Frontend (`http://localhost:5173`)

```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```

Available frontend scripts:
- `npm run dev` — Start Vite dev server
- `npm run build` — Build production bundle into `dist/`
- `npm run lint` — Run ESLint
- `npm run preview` — Preview production build locally

## Environment Variables

### `backend/.env`

| Variable | Description | Default / Example |
|---|---|---|
| `PORT` | Express server port | `3001` |
| `RESTAURANT_EMAIL` | Destination inbox for incoming orders | `morlaajay38@gmail.com` |
| `SMTP_HOST` | SMTP server host | `smtp.gmail.com` |
| `SMTP_PORT` | SMTP port | `587` |
| `SMTP_SECURE` | Use TLS (`true`/`false`) | `false` |
| `SMTP_USER` | SMTP login username | `your-sending-address@gmail.com` |
| `SMTP_PASS` | SMTP password / app password | `your-app-password` |
| `FROM_EMAIL` | Sender address on order emails | `your-sending-address@gmail.com` |

### `frontend/.env`

| Variable | Description | Default |
|---|---|---|
| `VITE_API_BASE_URL` | Base URL for the backend API | `http://localhost:3001` |

## API Endpoints

- `GET /` — Health message (`{ "message": "Wok Fusion order API" }`)
- `POST /order` — Validates customer details (`name`, `email`, `phone`, `address`, `paymentMethod`: `"cash" | "card"`) and `items`, then emails the order to `RESTAURANT_EMAIL`. Returns `200`, `400` (`{ errors }`), or `502` on mail failure.

## Team & Roadmap

See [Onboarding.md](./Onboarding.md) for branching conventions, technical rules, and the phase-wise delivery roadmap (database persistence, server-side pricing, restaurant admin dashboard, and cloud deployment).
