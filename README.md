![Tarladan Sat — engineering portfolio](docs/portfolio-banner.svg)

# Tarladan Sat — marketplace prototype

**Laravel · PHP · Sanctum · React · TypeScript · Vite**

An early-stage full-stack marketplace prototype focused on connecting producers and buyers. The repository demonstrates an independently organized front end and API rather than a finished or deployed commercial marketplace.

## What is implemented

- React feature modules for producer discovery, product details, requests, account settings and a store panel.
- Laravel API routes for user registration, login, password recovery, account lookup and logout.
- Sanctum-protected account and logout endpoints.
- Separate frontend and backend packages with their own build tools and framework structure.

```mermaid
flowchart LR
  A[React feature modules] --> B[Laravel REST API]
  B --> C[Sanctum authentication]
  B --> D[Laravel data layer]
```

## Repository layout

| Directory | Contents |
| --- | --- |
| [frontend](frontend) | React, TypeScript, Vite and feature-based UI |
| [backend](backend) | PHP 8.3+, Laravel, Sanctum and database structure |
| [API routes](backend/routes/api.php) | Implemented authentication endpoints |
| [Frontend feature modules](frontend/src/features) | UI organization |

## Local development

Prepare a disposable development database and copy the backend example environment configuration to a local `.env`. Never reuse production credentials.

```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
# configure the local database before migrating
php artisan migrate
php artisan serve
```

In a separate terminal:

```bash
cd frontend
npm ci
npm run dev
```

The repository contains framework test and lint/build entry points. End-to-end marketplace transactions and production readiness are not claimed. The setup commands are based on the checked-in package configuration, not a newly executed deployment.


[Ali Sönmez — engineering portfolio](https://github.com/Alisnmez/Alisnmez)
