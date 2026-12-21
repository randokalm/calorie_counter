# Calorie Counter

A web app for logging meals and tracking daily calories and macros. Users create an account, search a database of about 2,400 foods, enter how many grams they ate and see the day's totals for calories, protein, fat and carbs.

## Features

- Register and log in (passwords hashed with bcrypt, sessions with JWT)
- Food search over nutrition data loaded from CSV files at startup
- Add meals by type (breakfast, lunch, dinner, snack, other) with the amount in grams
- Daily summary: total calories and macros for the selected date
- Delete logged meals
- Each user only sees their own meals

## Tech stack

| Part | Tools |
| --- | --- |
| Frontend | React 19, Vite |
| Backend | Node.js, Express 5, PostgreSQL (`pg`), bcrypt, jsonwebtoken, csv-parser |
| Deployment | Render (backend serves the built frontend) |

## API

| Method | Route | Auth | Description |
| --- | --- | --- | --- |
| POST | `/auth/register` | - | Create an account |
| POST | `/auth/login` | - | Log in, returns a JWT |
| GET | `/api/foods?q=apple` | - | Search foods (up to 50 results) |
| GET | `/api/meals?date=YYYY-MM-DD` | JWT | Meals for a day |
| POST | `/api/meals` | JWT | Add a meal |
| DELETE | `/api/meals/:id` | JWT | Delete a meal |

The `users` and `meals` tables are created automatically when the server starts.

## Running locally

1. Copy `backend/.env.example` to `backend/.env` and fill in a PostgreSQL connection string and a long random `JWT_SECRET`.
2. Start the backend:

   ```bash
   cd backend
   npm install
   npm start
   ```

3. In another terminal, copy `frontend/.env.example` to `frontend/.env` and start the frontend:

   ```bash
   cd frontend
   npm install
   npm run dev
   ```

Never commit `.env` files; they are listed in `.gitignore`.
