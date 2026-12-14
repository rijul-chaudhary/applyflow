# ApplyFlow – Job Application Tracker

ApplyFlow is a MERN stack web application designed to help students and job seekers organize, manage, and track their job applications through a centralized dashboard.

The application aims to simplify the job search process by allowing users to maintain application records, monitor recruitment progress, and manage opportunities efficiently.

## Planned Features

- Add, update and delete job application records.
- Track application statuses such as Applied, Assessment, Interview, Offered and Rejected.
- Dashboard displaying application statistics.
- Search and filter applications.
- Persistent data storage using MongoDB.
- Responsive user interface.
- Input validation and error handling.

## Technology Stack

| Technology | Purpose |
|---|---|
| MongoDB | Database |
| Express.js | Backend framework |
| React.js | Frontend library |
| Node.js | JavaScript runtime |
| Mongoose | MongoDB object modelling |
| Axios | HTTP requests |
| Vite | Frontend development tooling |

## Project Architecture

The application follows a client-server architecture.

```text
ApplyFlow
│
├── frontend/
│   └── React.js application
│
├── backend/
│   ├── config/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   └── server.js
│
└── README.md
```

The React frontend communicates with the Express backend through REST APIs. The backend handles application logic, validation and database operations using MongoDB.

## Installation and Setup

### Prerequisites

- Node.js and npm
- MongoDB Atlas account or local MongoDB installation
- Git

### Backend Setup

```bash
cd backend
npm install
```

Configure the environment variables in a `.env` file.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
```

Start the backend:

```bash
npm run dev
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

The frontend and backend will run independently during development.

## Future Improvements

- Enhanced dashboard analytics.
- Improved application filtering.
- Additional usability improvements.

---
