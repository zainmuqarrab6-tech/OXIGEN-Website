# OxiGen Website

An online store for the OxiGen wellness brand. A React storefront talks to an Express API, which uses ERPNext as the source of products, customers and orders.

## Features

- **Shopping:** product catalogue, categories, search, cart, wishlist and checkout
- **Customer dashboard:** orders, tracking, addresses, profile and security settings
- **Order queue:** orders and sign-ups are queued and retried, and a circuit breaker pauses processing while ERPNext is unreachable
- **Caching:** product responses are cached and versioned to reduce ERP requests
- **Security:** Helmet, CSRF tokens, rate limiting, Zod validation and hashed auth tokens

## How it fits together

```mermaid
graph LR
    A[React storefront] --> B[Express API]
    B --> C[Product cache]
    B --> D[Order and sign-up queue]
    C --> E[(ERPNext)]
    D --> E
```

| Folder | Stack |
|:--|:--|
| `frontend/` | React 19, TypeScript, Vite, TanStack Router and Query, Tailwind CSS, shadcn/ui |
| `backend/` | Node.js, Express, TypeScript, Zod, Pino |

## Running locally

Requires Node.js and access to an ERPNext site.

```bash
git clone https://github.com/zainmuqarrab6-tech/OXIGEN-Website.git
cd OXIGEN-Website
npm install
npm install --prefix backend
npm install --prefix frontend
```

Create `backend/.env`. These settings are required; the server will not start without them.

```env
PORT=3000
FRONTEND_URL=http://localhost:5173
FRONTEND_ORIGIN=http://localhost:5173
ERPNEXT_URL=https://your-erpnext-site.example
ERPNEXT_API_KEY=your_key
ERPNEXT_API_SECRET=your_secret
WEBHOOK_SECRET=a_long_random_string
```

Create `frontend/.env`:

```env
VITE_API_URL=http://localhost:3000
```

Start both apps:

```bash
npm run dev
```

## License

[Apache 2.0](LICENSE)
