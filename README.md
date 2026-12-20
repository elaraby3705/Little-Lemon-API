# Little Lemon API

A role-based REST API for a restaurant: menu management, customer carts, orders, and a manager-to-delivery-crew workflow. Built with Django and Django REST Framework.

![Python](https://img.shields.io/badge/python-3.11+-3776AB)
![Django](https://img.shields.io/badge/django-5.x-092E20)
![DRF](https://img.shields.io/badge/DRF-3.15-A30000)
![Status](https://img.shields.io/badge/status-in%20development-F4CE14)
![License](https://img.shields.io/badge/license-MIT-blue)

## Table of contents

- [Overview](#overview)
- [Project status](#project-status)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Data model](#data-model)
- [Roles and permissions](#roles-and-permissions)
- [API reference](#api-reference)
- [Getting started](#getting-started)
- [Front-end template](#front-end-template)
- [Project structure](#project-structure)
- [Design decisions](#design-decisions)
- [Roadmap](#roadmap)
- [License](#license)

## Overview

Little Lemon serves four kinds of users, each with different responsibilities:

| User | What they do |
|---|---|
| Administrator | Full access through the Django admin and the API |
| Manager | Manages the menu and the Manager and Delivery Crew groups, and assigns orders to the delivery crew |
| Delivery crew | Sees the orders assigned to them and marks them delivered |
| Customer | Registers, browses the menu, manages a cart, places orders, and views their own orders |

A customer is any authenticated user who belongs to neither the Manager nor the Delivery Crew group. Roles come from Django's built-in groups, so no extra role table is needed.

## Project status

| Stage | State |
|---|---|
| Project setup, authentication, throttling, pagination | Done |
| Database schema and models | Done |
| Serializers, views, permissions | In progress |
| Menu, cart, and order endpoints | Planned |
| Tests | Planned |
| PostgreSQL, Docker, deployment | Planned |

Update this table as the work moves forward.

## Features

- [x] Token authentication (Djoser)
- [x] Relational schema with price snapshots on cart and order lines
- [ ] Role-based permissions (Manager, Delivery Crew, Customer)
- [ ] Menu CRUD with search, ordering, and filtering
- [ ] Page-number pagination on list endpoints
- [ ] Per-user cart
- [ ] Atomic cart-to-order conversion
- [ ] Manager-to-delivery-crew order workflow
- [ ] Rate limiting for anonymous and authenticated users
- [ ] Automated tests

## Tech stack

| Layer | Technology |
|---|---|
| Language | Python 3.11+ |
| Framework | Django, Django REST Framework |
| Auth | Djoser, DRF token authentication |
| Filtering | django-filter, DRF `SearchFilter`, `OrderingFilter` |
| Database | SQLite for development, PostgreSQL planned |
| Front end | Single-file HTML/JS template (`frontend/index.html`) |

## Data model

```mermaid
erDiagram
  AUTH_USER }o--o{ AUTH_GROUP : "member of"
  CATEGORY ||--o{ MENUITEM : classifies
  AUTH_USER ||--o{ CART : owns
  MENUITEM ||--o{ CART : "added as"
  AUTH_USER ||--o{ ORDERS : places
  AUTH_USER |o--o{ ORDERS : delivers
  ORDERS ||--|{ ORDERITEM : contains
  MENUITEM ||--o{ ORDERITEM : "snapshot of"
  CATEGORY {
    int id PK
    string slug UK
    string title
  }
  MENUITEM {
    int id PK
    string title
    decimal price
    bool featured
    int category_id FK
  }
  CART {
    int id PK
    int user_id FK
    int menuitem_id FK
    int quantity
    decimal unit_price
    decimal price
  }
  ORDERS {
    int id PK
    int user_id FK
    int delivery_crew_id FK
    bool status
    decimal total
    date date
  }
  ORDERITEM {
    int id PK
    int order_id FK
    int menuitem_id FK
    int quantity
    decimal unit_price
    decimal price
  }
```

Order `status`: `0` means the order is being prepared or is out for delivery (when a delivery crew member is assigned), and `1` means delivered.

## Roles and permissions

| Action | Anonymous | Customer | Delivery crew | Manager | Admin |
|---|:---:|:---:|:---:|:---:|:---:|
| Register, log in | yes | yes | yes | yes | yes |
| View menu items and categories | no | yes | yes | yes | yes |
| Create, update, delete menu items | no | no | no | yes | yes |
| Manage Manager and Delivery Crew groups | no | no | no | yes | yes |
| Manage own cart | no | yes | no | no | no |
| Place an order | no | yes | no | no | no |
| View own orders | no | yes | no | no | no |
| View all orders | no | no | no | yes | yes |
| Assign an order to a delivery crew member | no | no | no | yes | yes |
| View assigned orders | no | no | yes | no | no |
| Mark an assigned order as delivered | no | no | yes | yes | yes |

Unauthenticated requests return `401`. Authenticated requests without the required role return `403`. Requests for objects that do not belong to the caller are filtered out of the queryset and return `404`.

## API reference

Base paths: `/auth/` for accounts, `/api/` for the restaurant API. Send the token as `Authorization: Token <token>`.

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/users/` | Register (`username`, `email`, `password`) |
| GET | `/auth/users/me/` | Current user |
| POST | `/auth/token/login/` | Get an auth token |
| POST | `/auth/token/logout/` | Invalidate the token |

### Menu

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/menu-items` | List items (supports `search`, `ordering`, `page`) |
| POST | `/api/menu-items` | Create an item (manager, admin) |
| GET | `/api/menu-items/{id}` | Retrieve one item |
| PUT, PATCH, DELETE | `/api/menu-items/{id}` | Update or delete (manager, admin) |
| GET, POST | `/api/categories` | List or create categories (create: manager, admin) |

Examples: `/api/menu-items?search=pasta`, `/api/menu-items?ordering=-price`, `/api/menu-items?page=2`.

### Groups

| Method | Endpoint | Description |
|---|---|---|
| GET, POST | `/api/groups/manager/users` | List managers, add a user by `username` |
| DELETE | `/api/groups/manager/users/{userId}` | Remove a user from the group |
| GET, POST | `/api/groups/delivery-crew/users` | List delivery crew, add a user by `username` |
| DELETE | `/api/groups/delivery-crew/users/{userId}` | Remove a user from the group |

### Cart

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/cart/menu-items` | The current user's cart |
| POST | `/api/cart/menu-items` | Add an item (`menuitem`, `quantity`). The server sets the user, unit price, and line price |
| DELETE | `/api/cart/menu-items` | Clear the cart |

### Orders

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/orders` | Customer: own orders. Manager: all orders. Delivery crew: assigned orders |
| POST | `/api/orders` | Customer: turn the current cart into an order |
| GET | `/api/orders/{id}` | Retrieve an order (ownership enforced) |
| PUT, PATCH | `/api/orders/{id}` | Manager: assign `delivery_crew` and set `status`. Delivery crew: set `status` only |
| DELETE | `/api/orders/{id}` | Manager |

## Getting started

### Prerequisites

- Python 3.11 or newer
- Git

### Install

```bash
git clone https://github.com/<your-username>/little-lemon-api.git
cd little-lemon-api

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

The API is now at `http://127.0.0.1:8000/`.

### Create the roles

1. Open `http://127.0.0.1:8000/admin/` and log in as the superuser.
2. Under **Groups**, create two groups named exactly `Manager` and `Delivery Crew`.
3. Add users to them from the admin, or through the group endpoints once they are built.

### Try it

```bash
# Register
curl -X POST http://127.0.0.1:8000/auth/users/ \
  -H "Content-Type: application/json" \
  -d '{"username": "sara", "password": "use-a-strong-password"}'

# Log in
curl -X POST http://127.0.0.1:8000/auth/token/login/ \
  -H "Content-Type: application/json" \
  -d '{"username": "sara", "password": "use-a-strong-password"}'
```

### Configuration

Rate limits and pagination live in `REST_FRAMEWORK` in `settings.py`:

| Setting | Value |
|---|---|
| Anonymous throttle | 20 requests per minute |
| Authenticated throttle | 60 requests per minute |
| Page size | 5 |

Before deploying, move `SECRET_KEY`, `DEBUG`, and `ALLOWED_HOSTS` to environment variables.

## Front-end template

`frontend/index.html` is a single file with no build step. It covers login and registration, the menu (search, sorting, paging), the cart, orders, and a staff tab for managers.

Serve it from Django so it shares an origin with the API and needs no CORS setup: add it as a template and map it to `/` in the project `urls.py`.

## Project structure

```
little-lemon-api/
├── LittleLemon/            # project settings and root urls
├── LittleLemonAPI/
│   ├── models.py
│   ├── serializers.py
│   ├── permissions.py
│   ├── views.py
│   ├── urls.py
│   └── tests/
├── frontend/
│   └── index.html
├── docs/                   # design documents
├── manage.py
├── requirements.txt
└── README.md
```

## Design decisions

- **Groups for roles.** Manager and Delivery Crew are Django groups. A customer is anyone in neither group, so most users need no role row.
- **Price snapshots.** Cart and order lines store `unit_price` and `price`, and the order stores `total`. Changing a menu price later does not rewrite past orders. This is a deliberate step away from strict normalization.
- **Flat cart.** One row per user and menu item, with a unique constraint, because the cart is temporary state.
- **Atomic checkout.** Creating the order, copying the cart lines, and clearing the cart run in one database transaction.
- **Ownership by queryset.** Customers and delivery crew only ever query their own rows, so another user's order ID returns `404`.
- **Safe deletes.** Categories with items and menu items with order history cannot be deleted (`PROTECT`).
- **Decimals for money.** All prices use `DecimalField`.

## Roadmap

- [ ] Serializers, permission classes, and views
- [ ] Menu, cart, and order endpoints
- [ ] Unit and API tests
- [ ] System design notes and CRC cards in `docs/`
- [ ] PostgreSQL and Docker Compose
- [ ] OpenAPI schema with drf-spectacular
- [ ] Order status as a state machine (preparing, out for delivery, delivered, cancelled)
- [ ] CI with GitHub Actions

## License

MIT. See `LICENSE`. Change this if you prefer another license.

---

Built by Hammad Ibrahim.