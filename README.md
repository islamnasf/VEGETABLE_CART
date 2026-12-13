# Vegetable Cart API

REST API for ordering vegetables and fruit, with its own delivery drivers. Laravel 8 with JWT authentication.

## Features

- Customer authentication: register, login, phone verification, profile, logout.
- Delivery driver authentication (`/api/auth/*/delivery`) with the driver's own order flow: assigned orders, start delivery, finish delivery, current order, finished orders.
- Countries and addresses for each customer.
- Categories, products and product photos, with an `adminCheck` middleware guarding category and product creation.
- Search endpoint, favourites.
- API resources for the JSON responses.

## Tech stack

- PHP 7.3+ / 8.0, Laravel 8
- MySQL (see `.env.example`)
- JWT authentication with `tymon/jwt-auth`

## Getting started

```bash
composer install
cp .env.example .env
php artisan key:generate
# set the DB_* values in .env
php artisan migrate
php artisan serve
```

Authenticate with `POST /api/auth/login`, then send the token as `Authorization: Bearer <token>`.

## Main endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/auth/register`, `/api/auth/login`, `/api/auth/verify` | Customer account and phone verification |
| POST | `/api/auth/login/delivery` | Delivery driver login |
| GET | `/api/delivery`, `/api/currentOrder`, `/api/finishOrder` | Driver's orders |
| POST | `/api/delivery/start/{id}`, `/api/delivery/finish/{id}` | Start / finish a delivery |
| GET/POST/PUT/DELETE | `/api/category`, `/api/product`, `/api/photo` | Catalogue |
| GET/POST/PUT/DELETE | `/api/country`, `/api/address` | Countries and addresses |
