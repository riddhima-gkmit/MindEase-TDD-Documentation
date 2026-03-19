## Project overview

SongList Backend is a Django + Django REST Framework API for running a
multi‑tenant music service. It powers tenants (venues), users, playlists,
song catalogues, and subscription billing.

- **Tenants** – each tenant represents a venue or organisation.
- **Users** – listener, admin, and super‑admin roles with JWT authentication.
- **Music data** – songs, genres, playlists, tenant–song links, and song requests.
- **Payments** – Razorpay‑backed subscriptions so tenants can become premium.

The backend is designed for production use:

- **Testing** – a central `tests/` package built on pytest, factory_boy, and DRF’s APIClient.
- **Optimisation & monitoring** – optional request profilers (Silk, PyInstrument), New Relic APM, and Locust load tests.
- **Deployment** – Docker and docker‑compose, GitHub Actions CI/CD, and an AWS EC2 host.

## How to use this documentation
If you’re new, start with:

1. **[Testing](testing.md)**: How we test the project with pytest, fixtures/factories, and coverage reporting.

2. **[Optimization](optimization.md)**: How we profile performance (Silk/PyInstrument/New Relic), prevent query inefficiencies, and run load tests with Locust.

3. **[Deployment](deployment.md)**: The end-to-end deployment flow from GitHub Actions to GHCR and AWS EC2, plus the Docker Compose runtime stack (including Nginx/SSL).


You can also browse the source code on GitHub at:
- `https://github.com/riddhima-gkmit/SongList-Backend.git`