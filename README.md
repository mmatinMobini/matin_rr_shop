# matin-rr-shop

A React 19 + TypeScript e-commerce storefront: browse products, open a product detail page, and manage a shopping cart. Product data is served by a local `json-server` mock REST API.

## Tech stack

- **React 19** + **TypeScript** + **Vite**
- **Tailwind CSS v4** for styling
- **React Router 7** for routing
- **Axios** for HTTP requests
- **json-server** as a mock backend (`data/db.json`)

## Getting started

Install dependencies and start the dev server:

```bash
npm install
npm run dev
```

In a second terminal, start the mock API on port 3000:

```bash
npx json-server data/db.json
```

The app calls `http://localhost:3000`, so both processes need to be running. Then open http://localhost:5173.

## Routes

| Route | Page |
| --- | --- |
| `/` | Home |
| `/Store` | Product listing |
| `/Product/:id` | Product detail |
| `/Cart` | Shopping cart |

## Project structure

```text
src/
  components/     Button, CartItem, Container, Layout, Navbar, ProductItem
  context/        ShoppingCardContext - shared cart state
  pages/          home, store, product, cart
  services/       api.ts - axios client for the json-server API
  type/           shared TypeScript types
data/
  db.json         mock product data
```

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Type-check and build for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |