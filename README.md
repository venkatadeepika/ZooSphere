# ZooSphere

A full-stack zoo management and visitor portal built with React, Express, MySQL, and Firebase Authentication.

ZooSphere helps visitors explore zoo information, view animals, plan visits, create an account, buy tickets, and make donations. It also provides a management interface for maintaining zoo records such as animals, classifications, enclosures, veterinarians, employees, and animal food.

## Screenshots

### Home

![ZooSphere home page](docs/screenshots/home.png)

### Animal catalog

![ZooSphere animal catalog](docs/screenshots/animals.png)

### Plan a visit

![ZooSphere visit information](docs/screenshots/visit.png)

### Login

![ZooSphere phone login](docs/screenshots/login.png)

## Features

### For visitors

- Explore the zoo mission, vision, and facilities
- Browse animals by classification
- View zoo timings and visit directions
- Log in or sign up using phone number OTP
- Purchase adult and child zoo tickets
- Make a donation

### For zoo administrators

- Add, view, and delete animal records
- Manage animal classifications
- Manage enclosures and enclosure occupancy
- Manage veterinarians and employees
- Manage animal food stock

## How it works

```text
React frontend (port 3000)
        |
        | Axios HTTP requests
        v
Express API server (port 3001)
        |
        | SQL queries
        v
MySQL database
```

- React renders the user interface and client-side routes.
- React Router manages navigation.
- React Context stores login state in the browser.
- Firebase Authentication verifies users through phone OTP.
- Express exposes REST-style endpoints for visitors and administrators.
- MySQL stores users, animals, tickets, donations, enclosures, staff, and food records.

## Tech stack

| Area | Technology |
|---|---|
| Frontend | React 18, React Router, Axios |
| Styling | Tailwind CSS, PostCSS |
| Authentication | Firebase Authentication |
| Backend | Node.js, Express |
| Database | MySQL |
| Runtime | Node.js 18 |

## Project structure

```text
zoosphere/
├── public/                 # Static public assets
├── src/
│   ├── Components/         # Shared UI components
│   ├── Pages/              # Visitor and management pages
│   ├── contexts/           # Login context
│   ├── assets/             # Images and media
│   ├── App.js              # Routes and application providers
│   └── firebase.js         # Firebase configuration
├── server/
│   ├── index.js            # Express API and routes
│   └── config/dbConn.js    # MySQL connection
├── docs/screenshots/       # README screenshots
├── zoosphere.sql           # MySQL database dump
├── package.json            # Frontend dependencies and scripts
└── README.md
```

## Prerequisites

Install the following before running the project:

- Node.js 18
- npm
- MySQL Server
- A Firebase project for phone authentication

## Local installation

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd zoosphere
```

### 2. Use the recommended Node.js version

```bash
nvm install 18.0.0
nvm use 18.0.0
```

### 3. Install frontend dependencies

```bash
npm install
```

### 4. Install backend dependencies

```bash
cd server
npm install
cd ..
```

### 5. Configure MySQL

Create the database:

```sql
CREATE DATABASE zoosphere;
USE zoosphere;
```

Import the SQL dump using MySQL Workbench or the command line:

```bash
mysql -u root -p zoosphere < zoosphere.sql
```

Update `server/config/dbConn.js` with your local MySQL credentials:

```javascript
const db = mysql.createConnection({
  host: "localhost",
  user: "root",
  password: "your_mysql_password",
  database: "zoosphere"
});
```

### 6. Configure Firebase

Enable **Phone** authentication in Firebase Authentication.

Replace the Firebase configuration in `src/firebase.js` with the configuration from your Firebase project. Configure an accepted test domain or reCAPTCHA setup when running locally.

## Run the application

Start the frontend in the project root:

```bash
npm start
```

Open:

```text
http://localhost:3000
```

Start the backend in a second terminal:

```bash
cd server
node index.js
```

The API listens on:

```text
http://localhost:3001
```

The MySQL service must be running for animal, ticket, donation, login, and administration features to work.

## Main routes

| Route | Purpose |
|---|---|
| `/` | Home page and zoo information |
| `/animal` | Browse the animal catalog |
| `/visit` | Zoo timings and visitor information |
| `/login` | Phone number login |
| `/donate` | Donation form |
| `/book-ticket` | Ticket booking |
| `/animal-form` | Add animal |
| `/enclosure-form` | Add enclosure |
| `/vet-form` | Add veterinarian |
| `/employee-form` | Add employee |
| `/classification-form` | Add classification |
| `/animal-food-form` | Add animal food |

## Database overview

The SQL dump includes tables for:

- Users
- Animals
- Classifications
- Enclosures
- Veterinarians
- Employees
- Animal food
- Tickets
- Donations

The dump also includes MySQL triggers that update animal and enclosure counts when records are created or deleted.

## Current limitations

- MySQL must be configured separately.
- Firebase credentials must belong to your own Firebase project.
- Several external images are loaded by URL.
- Backend endpoints do not currently use server-side authorization middleware.
- The repository's existing database and authentication setup should not be deployed as-is to production.

## Authors

- Mahammad Siraj Cheruvu
- Appala Venkata Avinash
- Posam Yeswanth Reddy

## License

This project is licensed under the MIT License.
