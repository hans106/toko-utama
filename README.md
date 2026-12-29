# Toko Utama — Product Catalog Website

A product catalog website with an admin panel, built for **Toko Utama**, my family's wholesale grocery & tobacco store in Karanganyar, Indonesia. It lets resellers and new customers see the store's products and their availability online.

> **Status:** previously deployed on Railway. The live site is currently offline, but you can run it locally with the steps below.

## Overview

This is a personal project, not a course assignment. My father, who runs the store, was the client. The work covered requirement gathering, database design, feature development, and deployment.

The client's core need was **online visibility for reseller customers**, not a full POS/inventory system, so the product scope was intentionally kept focused: a public product catalog + an admin panel to manage it.

## Features

- Public-facing product catalog (categories, availability status)
- Admin panel behind login (Laravel Breeze), with public registration turned off
- Product & category CRUD, image management
- Store settings (address, opening hours, WhatsApp number)
- WhatsApp chat links for customer inquiries
- Responsive UI for both desktop and mobile

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Laravel 13 |
| Frontend | Blade, Tailwind CSS |
| Database | SQLite |
| Auth | Laravel Breeze |
| Deployment | Docker, Nginx, PHP-FPM (via Supervisor), Railway |

## Architecture Notes

- Single Laravel application (Blade-rendered, no separate SPA) — chosen for simplicity and fast delivery given the client's actual needs.
- SQLite was chosen over MySQL/Postgres to keep infrastructure lightweight for a small-scale UMKM use case.
- Includes a custom Docker setup (Nginx + PHP-FPM via Supervisor), which was used to deploy the app to Railway.

## Database Design (ERD Summary)

- `categories` — product categories
- `products` — includes an `is_available` flag to reflect "Habis" (out of stock) state; intentionally has no price/stock columns, since inventory tracking wasn't part of the client's requirement
- `store_settings` — address, opening hours, and WhatsApp number
- `users` — admin accounts; every logged-in user has the same access

## Local Setup

Requires PHP 8.3+, Composer, and Node.js.

```bash
git clone https://github.com/hans106/toko-utama.git
cd toko-utama
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan storage:link
npm install
npm run build
php artisan serve
```

The seeder creates a local test account. Its login details are in `database/seeders/DatabaseSeeder.php`.

## Author

**Hans Vere Liem** — Informatics student, Full Stack Development, Universitas Ciputra Surabaya
[LinkedIn](https://www.linkedin.com/in/hans-vere-liem-013810323) · [GitHub](https://github.com/hans106)

---

*Built for my family's store and shared here as part of my portfolio.*
