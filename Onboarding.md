# Wok-Fusion Project Onboarding

## 1. Project overview

Wok-Fusion is a restaurant takeout ordering platform.

Customers should be able to:

- Browse the food menu.
- Customize selected meals.
- Add items to a cart.
- Submit contact and payment information.
- Place an order.
- Receive order confirmation.

The current project contains:

- React/Vite frontend.
- Node.js/Express backend.
- Food menu and Bento Box customization.
- Shopping cart.
- Checkout validation.
- Email-based order delivery through SMTP.

At the moment, orders are sent by email and are not stored in a database. There is also no restaurant admin dashboard.

## 2. Long-term goal

The final goal is to build a production-ready restaurant platform where:

- Customers can order from mobile or desktop.
- Restaurant staff can manage orders from an admin dashboard.
- Orders, menu items, prices, and statuses are stored safely.
- The project has automated testing and deployment.
- The application has proper security, monitoring, backups, and documentation.

The first important milestone is:

> A customer can search the menu, customize a meal, add it to the cart, place an order, and the restaurant can view and update that order from an admin dashboard.

## 3. Team responsibilities

### Full-stack developer

Responsible for:

- React pages and components.
- Frontend state and cart behavior.
- Backend API routes.
- Validation and business rules.
- Database schema and migrations.
- API contracts.
- Automated tests.
- Accessibility and responsive design.
- Feature documentation.

### DevOps/cloud architect

Responsible for:

- Local development infrastructure.
- Docker and Docker Compose.
- CI/CD pipelines.
- Cloud hosting.
- Domains, HTTPS, and networking.
- Secrets and environment variables.
- Database hosting and backups.
- Logging, monitoring, and alerts.
- Deployment reliability and cost management.

### Shared responsibilities

Both team members share:

- Requirements.
- Architecture decisions.
- Security decisions.
- Code reviews.
- Testing the complete user journey.
- Project planning.
- Documentation.

## 4. Application architecture

This Mermaid diagram uses features the terminal renderer doesn't support.
flowchart LR
    Customer[Customer browser] --> Frontend[React/Vite frontend]
    Frontend --> API[Express backend API]
    API --> Validation[Order validation]
    API --> Email[SMTP or email provider]
    Email --> Restaurant[Restaurant inbox]
    API --> Database[(PostgreSQL later)]
    Frontend --> StaticHosting[Static hosting/CDN]
    API --> CloudHosting[Cloud backend hosting]
    CloudHosting --> Monitoring[Logs and monitoring]
    Secrets[Secret manager] --> CloudHosting

## 5. Local setup

### Prerequisites

Install:

- Git.
- Node.js LTS.
- npm.
- VS Code or another code editor.
- Docker, when containerization is introduced.
- GitHub access.
- Slack or Discord for communication.

### Clone the repository

git clone https://github.com/AjayMorla02/Wok-Fusion.git
cd Wok-Fusion

Check the repository:

git status
git branch --show-current
git remote -v

### Start the frontend

cd frontend
npm install
npm run dev

If a package-lock.json exists, clean installations can use:

npm ci

### Start the backend

Open another terminal:

cd ~/Personal-Projects/Wok-Fusion/backend
npm install
cp .env.example .env
npm start

The backend normally runs on port 3001.

The frontend normally runs on the Vite URL shown in the terminal.

### Environment variables

Never commit .env.

The backend .env contains:

- Restaurant email.
- SMTP host.
- SMTP username.
- SMTP password.
- Server port.

The frontend can use:

VITE_API_BASE_URL=http://localhost:3001

### Local testing checklist

Test:

1. Navigation.
2. Menu rendering.
3. Add-to-cart functionality.
4. Quantity updates.
5. Bento Box customization.
6. Checkout validation.
7. Backend connection.
8. Order submission.
9. Email delivery.

## 6. Daily development workflow

This Mermaid diagram doesn't fit the current terminal width.
flowchart LR
    Issue[GitHub Issue] --> Branch[Create branch]
    Branch --> Develop[Develop locally]
    Develop --> Test[Run lint and tests]
    Test --> Push[Push branch]
    Push --> PR[Open Pull Request]
    PR --> Review[Code review]
    Review --> CI{CI passes?}
    CI -- No --> Develop
    CI -- Yes --> Merge[Merge to main]
    Merge --> Staging[Deploy staging]
    Staging --> Verify[Acceptance testing]
    Verify --> Production[Deploy production]
    Production --> Monitor[Monitor system]

### Work process

1. Create a GitHub Issue.
2. Write acceptance criteria.
3. Assign an owner.
4. Create a branch.
5. Implement the smallest useful change.
6. Test locally.
7. Open a Pull Request.
8. Review the code.
9. Merge only when CI passes.
10. Test in staging.
11. Deploy to production.

### Branch naming

feature/menu-search
feature/admin-dashboard
fix/checkout-validation
chore/docker-setup
docs/onboarding

### Commit examples

feat: add menu search
fix: validate checkout phone number
chore: add Docker setup
docs: update onboarding guide

### Definition of done

A task is complete when:

- Acceptance criteria are satisfied.
- Tests pass.
- Code is reviewed.
- No secrets are committed.
- Documentation is updated.
- The feature works from a clean checkout.
- The Pull Request explains how it was tested.

## 7. Phase-wise development plan

### Phase 0: Foundation

| Full-stack developer | DevOps/cloud architect |
|---|---|
| Document current frontend and backend behavior. | Define local, staging, and production environments. |
| Improve existing tests. | Standardize Node.js and environment variables. |
| Document API requests and responses. | Protect the main branch. |
| Improve the README. | Create the first GitHub Actions workflow. |
| Record current limitations. | Define secrets and deployment strategy. |

Technology: Git, GitHub, Node.js LTS, npm, React, Vite, Express, ESLint, Playwright, GitHub Actions.

Outcome: Any developer can clone, install, run, and test the project.

### Phase 1: Customer experience

| Full-stack developer | DevOps/cloud architect |
|---|---|
| Add menu search and filters. | Improve repeatable local setup. |
| Move menu data out of App.jsx. | Add optional Docker Compose support. |
| Improve cart and mobile behavior. | Add health checks and service documentation. |
| Add loading and error states. | Add frontend build and end-to-end checks to CI. |
| Improve accessibility and SEO. | Store CI artifacts and test reports. |

Technology: React, JavaScript, CSS, Vite, local storage, Playwright, axe-core, Docker Compose.

Outcome: Customers can browse and create an order reliably.

### Phase 2: Database and reliable ordering

| Full-stack developer | DevOps/cloud architect |
|---|---|
| Design order and customer models. | Provision development and staging PostgreSQL. |
| Add migrations and database services. | Configure database access and backups. |
| Calculate prices on the backend. | Store database credentials securely. |
| Add order IDs and statuses. | Add database migration deployment steps. |
| Add API and integration tests. | Add database health checks and rollback plans. |

Technology: Node.js, Express, PostgreSQL, SQL or an ORM, migrations, Docker, secret management.

Outcome: Orders survive server restarts and can be retrieved later.

### Phase 3: Restaurant admin dashboard

| Full-stack developer | DevOps/cloud architect |
|---|---|
| Build admin login. | Define administrator access policies. |
| Build order list and order details. | Protect staging and production access. |
| Add order status changes. | Add audit logs and monitoring. |
| Add menu management. | Configure operational backups. |
| Test authorization. | Review public network exposure. |

Technology: React, Express, PostgreSQL, authentication, role-based access control, structured logging.

Outcome: Restaurant staff can manage orders without relying only on email.

### Phase 4: Security and payments

| Full-stack developer | DevOps/cloud architect |
|---|---|
| Integrate Stripe or another payment provider. | Configure HTTPS, domains, and secure networking. |
| Handle payment webhooks. | Add rate limiting and security monitoring. |
| Add authorization checks. | Run vulnerability and dependency scans. |
| Add privacy and data-retention behavior. | Define incident response and disaster recovery. |
| Add failure-path security tests. | Separate production secrets and permissions. |

Technology: Payment provider, webhooks, HTTPS, rate limiting, security headers, secret manager.

Outcome: The system can safely handle real customers and payments.

### Phase 5: CI/CD and cloud deployment

| Full-stack developer | DevOps/cloud architect |
|---|---|
| Keep builds and tests reliable. | Build deployment pipelines. |
| Add staging end-to-end tests. | Containerize the backend. |
| Document releases and migrations. | Deploy frontend and backend. |
| Test rollback compatibility. | Configure staging and production approvals. |
| Fix CI and staging defects. | Configure logs, alerts, uptime checks, and costs. |

Technology: Docker, Docker Compose, GitHub Actions, container registry, static hosting, cloud hosting, CDN, monitoring.

Outcome: Code can move safely from Pull Request to staging and production.

### Phase 6: Growth and optimization

| Full-stack developer | DevOps/cloud architect |
|---|---|
| Add analytics and customer notifications. | Review performance and cloud costs. |
| Optimize frontend and database queries. | Add caching and autoscaling when needed. |
| Add promotions and loyalty features. | Test backup restoration and failover. |
| Add business reports. | Create availability and latency dashboards. |
| Continue refactoring. | Remove unnecessary infrastructure. |

Technology: Analytics, caching, queues, CDN, PostgreSQL optimization, background workers, autoscaling, infrastructure as code.

## 8. Important technical rules

1. Never trust prices or totals sent by the browser.
2. Never commit .env, passwords, or API keys.
3. Never store raw payment-card details.
4. Do not expose private customer information in logs.
5. Keep main deployable.
6. Add a test when fixing a bug.
7. Keep staging and production separate.
8. Document architecture decisions.
9. Prefer managed databases and secret managers.
10. Start simple and add infrastructure only when the product requires it.

## 9. First team milestone

The first major release should deliver:

> Menu search, customization, cart, checkout, email confirmation, database-backed orders, and a basic restaurant admin dashboard.

This gives you full-stack experience and gives your friend practical DevOps experience with environments, databases, deployment, secrets, monitoring, and cloud architecture