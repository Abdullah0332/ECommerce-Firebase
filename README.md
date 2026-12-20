# ECommerce-Firebase

A full-stack online shop with a customer storefront and an admin panel. The React client uses Firebase Authentication for customer accounts, and an Express API stores users, products and orders in MongoDB.

## Features

Customers:

- Sign up with email verification, sign in and password reset through Firebase
- Browse products, view product details and manage a cart
- Checkout in three steps: user, shipping and payment details
- Payment by cash on delivery, or by manual transfer with an uploaded screenshot
- Order history and PDF invoice download

Admin, under `/admin`:

- Separate sign-in and a dashboard with user, product and order counts
- Create, edit and delete products
- View users and orders

## Built with

- Client: React (Create React App), React Router, Material-UI, React Bootstrap, Firebase, Axios, React Spring, React Lottie
- Server: Node.js, Express, Mongoose, jsonwebtoken, bcryptjs, PDFKit, dotenv

## Project structure

- `client/src/components/Shop/`: storefront, cart, checkout and orders
- `client/src/components/User/`: customer sign-in and sign-up
- `client/src/components/Admin/`: admin panel
- `server/routes/`, `server/controller/`, `server/model/`: API
- `server/middleware/authJWT.js`: token check
- `server/data/invoices/`: generated invoices

## Getting started

1. Create a Firebase project with email and password sign-in enabled. Copy `client/.env.example` to `client/.env` and fill in its web configuration.
2. Create `server/.env` from `server/.env.example`.
3. The API address is hardcoded in the client components. Replace it with the local server address, for example `http://localhost:5000`.
4. The client checks tokens in `client/src/App.js` with `REACT_APP_JWT_SECRET`, which has to match the server's `secret`.
5. Admin sign-in looks up an account in the `users` collection and compares the password as plain text, so an admin record has to be added to the database by hand.

Start the server:

```bash
cd server
npm install
npm start
```

Start the client:

```bash
cd client
npm install
npm start
```

## Environment variables

Set in `server/.env`:

- `PORT`: port for the API, 5000 if not set
- `MONGO_URI`: MongoDB connection string
- `secret`: key for signing JSON Web Tokens

Set in `client/.env`: the `REACT_APP_FIREBASE_*` values from the Firebase console, and `REACT_APP_JWT_SECRET`.

## Status and limitations

- Learning project from 2021. It uses older library versions and may need an older Node.js release.
- The Heroku address in the client code no longer responds.
- Not suitable for real customers: the customer sign-in route on the API issues a token without checking the password, admin routes do not check for an admin role, and the signing key is present in the client.
- There is no online payment integration.
