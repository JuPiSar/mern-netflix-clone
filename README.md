# MERN Netflix Clone

A full-stack Netflix clone application built using the MERN stack (MongoDB, Express, React, Node.js). This project replicates the core functionality of Netflix, allowing users to browse movies and TV shows, search for content, and view details.

## Features

- **Authentication**: User registration and login with JWT authentication and cookies.
- **Browse Content**: View popular, trending, and top-rated movies and TV shows.
- **Search**: Search functionality to find specific content.
- **Trailers**: Watch trailers for movies and TV shows.
- **Responsive Design**: Optimized for both desktop and mobile devices.
- **Protected Routes**: Secure endpoints ensuring only authenticated users can access content.

## Tech Stack

- **Frontend**: React, Vite.
- **Backend**: Node.js, Express.js.
- **Database**: MongoDB.
- **Authentication**: JSON Web Tokens (JWT), Cookie Parser.
- **External API**: TMDB (The Movie Database) API.

## Prerequisites

Before you begin, ensure you have met the following requirements:

- **Node.js**: Installed on your local machine.
- **MongoDB**: A MongoDB URI (local or Atlas).
- **TMDB API Key**: Get an API key from [The Movie Database](https://www.themoviedb.org/documentation/api).

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/mern-netflix-clone.git
cd mern-netflix-clone
```

### 2. Install Dependencies

Install dependencies for both the backend and frontend.

**Root (Backend):**
```bash
npm install
```

**Frontend:**
```bash
cd frontend
npm install
cd ..
```

### 3. Environment Variables

Create a `.env` file in the root directory and add the following variables:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
NODE_ENV=development
JWT_SECRET=your_jwt_secret_key
TMDB_API_KEY=your_tmdb_api_key
```

### 4. Run the Application

You can run the backend and frontend concurrently if you have a script set up, or run them in separate terminals.

**Backend:**
```bash
npm run dev
# or
node backend/server.js
```

**Frontend:**
```bash
cd frontend
npm run dev
```

## Deployment

The application is set up for deployment. In production mode, the backend serves the static frontend files from `frontend/dist`.

1.  **Build the frontend:**
    ```bash
    cd frontend
    npm run build
    cd ..
    ```

2.  **Start the server:**
    ```bash
    NODE_ENV=production node backend/server.js
    ```

## License

This project is licensed under the MIT License.