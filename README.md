# HomelyHub

HomelyHub is a full-stack property rental platform where users can discover stays, view property details, create accommodation listings, manage profiles, make bookings, and generate AI-powered travel plans.

## Live Website
[Visit HomelyHub](https://homelyhubai.netlify.app/)

![HomelyHub preview](frontend/public/readme/wsa-homelyhub-app-screenshot.jpg)

## Features

- Browse and search rental properties
- Filter properties by location, room type, price, and amenities
- View property images, amenities, availability, location, and booking details
- User signup, login, logout, profile updates, and password recovery
- Protected routes for bookings and account management
- Create accommodation listings with image uploads
- View personal accommodation listings
- Create and review booking details
- Demo/simulated booking payment flow
- AI-generated day-by-day trip plans with recommended matching stays
- Responsive React interface

## Tech Stack

### Frontend

- React 18
- Vite
- Redux Toolkit and React Redux
- React Router
- Axios
- Leaflet and React Leaflet
- Ant Design
- GSAP

### Backend

- Node.js
- Express
- MongoDB and Mongoose
- JSON Web Tokens
- bcrypt
- ImageKit
- Nodemailer and Mailgen
- Groq SDK

## Project Structure

```text
homelyHub/
├── frontend/
│   ├── public/
│   └── src/
│       ├── ai/
│       ├── components/
│       ├── css/
│       ├── store/
│       └── utils/
└── backend/
    └── src/
        ├── ai/
        ├── controllers/
        ├── models/
        ├── routes/
        └── utils/
```

## Prerequisites

- Node.js 18 or later
- npm
- MongoDB database
- ImageKit account
- Groq API key
- SMTP/Mailtrap credentials for password-reset emails

## Environment Variables

Create `backend/.env` with:

```env
PORT=8080
NODE_ENV=development
ORIGIN_ACCESS_URL=http://localhost:5173
MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=7d
JWT_COOKIE_EXPIRES_IN=7

IMAGEKIT_PUBLICKEY=your_imagekit_public_key
IMAGEKIT_PRIVATEKEY=your_imagekit_private_key
IMAGEKIT_URLENDPOINT=your_imagekit_url_endpoint

MAILTRAP_SMTP_HOST=your_smtp_host
MAILTRAP_SMTP_USER=your_smtp_user
MAILTRAP_SMTP_PASS=your_smtp_password

Groq_API_KEY=your_groq_api_key
```

Create `frontend/.env` with:

```env
VITE_API_BASE_URL=http://localhost:8080/api/v1/rent
```

Never commit `.env` files or real API keys to GitHub. The repository `.gitignore` excludes `.env` files.

## Installation and Running Locally

### 1. Clone the repository

```bash
git clone https://github.com/khushi2931/homelyHub.git
cd homelyHub
```

### 2. Start the backend

```bash
cd backend
npm install
npm run dev
```

The API server starts on `http://localhost:8080` by default.

### 3. Start the frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Vite will print the local frontend URL, typically `http://localhost:5173`.

## API Overview

| Area | Base route |
| --- | --- |
| Users and authentication | `/api/v1/rent/user` |
| Properties | `/api/v1/rent/listing` |
| Bookings | `/api/v1/rent/user/booking` |
| AI trip planner | `/api/v1/rent/trip` |

Example endpoints:

- `GET /api/v1/rent/listing`
- `GET /api/v1/rent/listing/:id`
- `POST /api/v1/rent/user/signup`
- `POST /api/v1/rent/user/login`
- `GET /api/v1/rent/user/me`
- `POST /api/v1/rent/user/newAccommodation`
- `GET /api/v1/rent/user/myAccommodation`
- `POST /api/v1/rent/user/booking/create-order`
- `POST /api/v1/rent/user/booking/verify-payment`
- `POST /api/v1/rent/trip`

## Available Scripts

### Backend

```bash
npm run dev    # Run with Node.js
npm start      # Start the server
```

### Frontend

```bash
npm run dev
npm run build
npm run preview
npm run lint
```

## Payment Note

The current booking flow demonstrates payment at the application level: it creates a local demo order ID and can confirm a booking as paid. It does not currently integrate a live payment gateway. Add a production payment provider and server-side payment verification before accepting real payments.

## Deployment

Before deployment:

1. Set all production environment variables on the backend host.
2. Set `ORIGIN_ACCESS_URL` to the deployed frontend URL.
3. Set `VITE_API_BASE_URL` to the deployed backend API URL.
4. Ensure MongoDB allows connections from the backend host.
5. Build the frontend with `npm run build`.
6. Configure the frontend host to return `index.html` for client-side routes.
7. Use HTTPS in production so authentication cookies work correctly.

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Run frontend lint/build checks.
5. Open a pull request.

## License

No license has been specified for this project. Add a `LICENSE` file if you want to define how others may use the code.
