# Medi-Aid with Node.js

A hospital website served by Express, with doctor and patient registration.

## Getting started

```bash
git clone https://github.com/0xzahed/Medi-Aid-Node-js.git
cd Medi-Aid-Node-js
npm install
cp .env.example .env
node src/server.js
```

## Routes

| Method | Route | Purpose |
|---|---|---|
| GET | `/` | Home page |
| GET | `/appointment` | Appointment page |
| GET | `/doctorlist` | Doctor list |
| GET | `/service` | Services |
| GET | `/login` | Login page |
| GET | `/register` | Registration page |
| POST | `/register` | Submit a registration with two files |

## Good to know

- The server runs at http://localhost:7000.
- Set your MongoDB address as `DATABASE_URL` in `.env`.
- Needs Node.js 20.19 or newer.

## Built with

Node.js, Express, MongoDB with Mongoose, Multer, HTML and Tailwind CSS.
