# MinuteMart

A quick-commerce web application built with Express, MySQL and browser JavaScript. Includes product catalogs, location-based availability, cart management, order workflows and delivery partner administration.

## Local setup

Install Node.js 22 and MySQL. Run `npm ci`, copy `.env.example` to `.env`, and configure a dedicated development database and a random session secret. Email OTP and password reset require a configured mail account. Run `npm start` and open http://localhost:5000.

The repository does not include a complete database schema migration; an existing compatible schema is required. Use synthetic data only. This is a prototype and is not ready for public production deployment without authentication, authorization and upload security review.

## Verification

Run `node --check server.js` to check server syntax. Full integration testing requires MySQL and suitable test fixtures.
