# Streamvault

A backend service for uploading and streaming videos, built with Node.js and Express. Supports chunked video delivery, file uploads via middleware, and is containerized with Docker.

## Features

- Video upload with multer middleware
- Chunked video streaming using HTTP range requests
- REST API for video management
- JSON-based lightweight database
- Dockerized for easy deployment

## Tech Stack

- **Node.js** + **Express**
- **Multer** for file uploads
- **LowDB** for JSON storage
- **Docker**

## Project Structure

​```
Streamvault/
├── controllers/
│   └── videoController.js
├── routes/
│   └── videoRoutes.js
├── middleware/
│   └── upload.js
├── db/
│   └── lowdb.js
├── server.js
├── Dockerfile
└── package.json
​```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/videos/upload` | Upload a video file |
| GET | `/api/videos` | List all videos |
| GET | `/api/videos/stream/:id` | Stream a video by ID |

## Getting Started

​```bash
npm install
node server.js
​```

## Docker

​```bash
docker build -t streamvault .
docker run -p 3000:3000 streamvault
​```
