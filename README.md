# VideoTube - YouTube-like Backend API

A production-ready RESTful backend API inspired by YouTube, built with Node.js, Express.js, and MongoDB. Features complete user authentication, video management, social interactions, and more.

---

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express.js v5
- **Database:** MongoDB with Mongoose ODM
- **Authentication:** JWT (Access + Refresh Token strategy)
- **File Uploads:** Multer + Cloudinary
- **Password Hashing:** bcrypt
- **API Testing:** Postman

---

## Features

- JWT-based authentication with access and refresh token rotation
- Secure file uploads (avatar, cover image, videos, thumbnails) via Cloudinary
- Full user profile management
- Video publishing with view tracking and watch history
- Tweet/post creation and management
- Comment system with pagination
- Like/unlike system for videos, comments, and tweets
- Channel subscription system
- Playlist creation and management
- Channel dashboard with aggregated stats

---

## Project Structure

```
src/
├── controllers/        # Route handler logic
│   ├── user.controller.js
│   ├── video.controller.js
│   ├── tweet.controller.js
│   ├── comment.controller.js
│   ├── like.controller.js
│   ├── subscription.controller.js
│   ├── playlist.controller.js
│   ├── dashboard.controller.js
│   └── healthcheck.controller.js
├── models/             # Mongoose schemas
│   ├── user.model.js
│   ├── video.model.js
│   ├── tweet.model.js
│   ├── comment.model.js
│   ├── like.model.js
│   ├── subscription.model.js
│   └── playlist.model.js
├── routes/             # Express routers
│   ├── user.routes.js
│   ├── video.routes.js
│   ├── tweet.routes.js
│   ├── comment.routes.js
│   ├── like.routes.js
│   ├── subscription.routes.js
│   ├── playlist.routes.js
│   ├── dashboard.routes.js
│   └── healthcheck.routes.js
├── middlewares/        # Custom middleware
│   ├── auth.middleware.js
│   ├── multer.middleware.js
│   └── error.middleware.js
├── utils/              # Utility helpers
│   ├── ApiError.js
│   ├── ApiResponse.js
│   ├── asyncHandler.js
│   └── cloudinary.js
├── db/
│   └── index.js        # MongoDB connection
├── app.js              # Express app setup
└── index.js            # Server entry point
```

---

### Environment Variables

```env
PORT=8000
CORS_ORIGIN=*
MONGODB_URI=mongodb_connection_string

ACCESS_TOKEN_SECRET=access_token_secret
ACCESS_TOKEN_EXPIRY=1d

REFRESH_TOKEN_SECRET=refresh_token_secret
REFRESH_TOKEN_EXPIRY=10d

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

### Run the Server

```bash
# Development
npm run dev

# Production
npm start
```

Server runs at `http://localhost:8000`

---

## API Endpoints

### Health Check

| Method | Endpoint              | Description          |
| ------ | --------------------- | -------------------- |
| GET    | `/api/v1/healthcheck` | Server health status |

### Users

| Method | Endpoint                        | Auth | Description            |
| ------ | ------------------------------- | ---- | ---------------------- |
| POST   | `/api/v1/users/register`        | No   | Register new user      |
| POST   | `/api/v1/users/login`           | No   | Login user             |
| POST   | `/api/v1/users/logout`          | Yes  | Logout user            |
| POST   | `/api/v1/users/refresh-token`   | No   | Refresh access token   |
| POST   | `/api/v1/users/change-password` | Yes  | Change password        |
| GET    | `/api/v1/users/current-user`    | Yes  | Get current user       |
| PATCH  | `/api/v1/users/update-account`  | Yes  | Update account details |
| PATCH  | `/api/v1/users/avatar`          | Yes  | Update avatar          |
| PATCH  | `/api/v1/users/cover-image`     | Yes  | Update cover image     |
| GET    | `/api/v1/users/c/:username`     | Yes  | Get channel profile    |
| GET    | `/api/v1/users/history`         | Yes  | Get watch history      |

### Videos

| Method | Endpoint                                 | Auth | Description           |
| ------ | ---------------------------------------- | ---- | --------------------- |
| GET    | `/api/v1/videos`                         | Yes  | Get all videos        |
| POST   | `/api/v1/videos`                         | Yes  | Publish a video       |
| GET    | `/api/v1/videos/:videoId`                | Yes  | Get video by ID       |
| PATCH  | `/api/v1/videos/:videoId`                | Yes  | Update video          |
| DELETE | `/api/v1/videos/:videoId`                | Yes  | Delete video          |
| PATCH  | `/api/v1/videos/toggle/publish/:videoId` | Yes  | Toggle publish status |

### Tweets

| Method | Endpoint                      | Auth | Description     |
| ------ | ----------------------------- | ---- | --------------- |
| POST   | `/api/v1/tweets`              | Yes  | Create tweet    |
| GET    | `/api/v1/tweets/user/:userId` | Yes  | Get user tweets |
| PATCH  | `/api/v1/tweets/:tweetId`     | Yes  | Update tweet    |
| DELETE | `/api/v1/tweets/:tweetId`     | Yes  | Delete tweet    |

### Subscriptions

| Method | Endpoint                                | Auth | Description             |
| ------ | --------------------------------------- | ---- | ----------------------- |
| POST   | `/api/v1/subscriptions/c/:channelId`    | Yes  | Toggle subscription     |
| GET    | `/api/v1/subscriptions/c/:channelId`    | Yes  | Get channel subscribers |
| GET    | `/api/v1/subscriptions/u/:subscriberId` | Yes  | Get subscribed channels |

### Comments

| Method | Endpoint                        | Auth | Description        |
| ------ | ------------------------------- | ---- | ------------------ |
| GET    | `/api/v1/comments/:videoId`     | Yes  | Get video comments |
| POST   | `/api/v1/comments/:videoId`     | Yes  | Add comment        |
| PATCH  | `/api/v1/comments/c/:commentId` | Yes  | Update comment     |
| DELETE | `/api/v1/comments/c/:commentId` | Yes  | Delete comment     |

### Likes

| Method | Endpoint                            | Auth | Description         |
| ------ | ----------------------------------- | ---- | ------------------- |
| POST   | `/api/v1/likes/toggle/v/:videoId`   | Yes  | Toggle video like   |
| POST   | `/api/v1/likes/toggle/c/:commentId` | Yes  | Toggle comment like |
| POST   | `/api/v1/likes/toggle/t/:tweetId`   | Yes  | Toggle tweet like   |
| GET    | `/api/v1/likes/videos`              | Yes  | Get liked videos    |

### Playlists

| Method | Endpoint                                       | Auth | Description                |
| ------ | ---------------------------------------------- | ---- | -------------------------- |
| POST   | `/api/v1/playlist`                             | Yes  | Create playlist            |
| GET    | `/api/v1/playlist/:playlistId`                 | Yes  | Get playlist by ID         |
| PATCH  | `/api/v1/playlist/:playlistId`                 | Yes  | Update playlist            |
| DELETE | `/api/v1/playlist/:playlistId`                 | Yes  | Delete playlist            |
| PATCH  | `/api/v1/playlist/add/:videoId/:playlistId`    | Yes  | Add video to playlist      |
| PATCH  | `/api/v1/playlist/remove/:videoId/:playlistId` | Yes  | Remove video from playlist |
| GET    | `/api/v1/playlist/user/:userId`                | Yes  | Get user playlists         |

### Dashboard

| Method | Endpoint                   | Auth | Description        |
| ------ | -------------------------- | ---- | ------------------ |
| GET    | `/api/v1/dashboard/stats`  | Yes  | Get channel stats  |
| GET    | `/api/v1/dashboard/videos` | Yes  | Get channel videos |

---

## Authentication

This API uses a dual-token authentication strategy:

- **Access Token** — short-lived (1 day), sent with every protected request as a Bearer token in the Authorization header
- **Refresh Token** — long-lived (10 days), stored in the database, used to issue new access tokens without requiring re-login

```
Authorization: Bearer <access_token>
```

---

## Key Design Decisions

- **Aggregation Pipelines** — used for complex queries like channel profile (subscriber counts), watch history (nested population), and dashboard stats (total views, likes)
- **Toggle Pattern** — subscriptions and likes use a check-then-create-or-delete pattern to handle state efficiently
- **Cloudinary Integration** — files are temporarily stored via Multer, uploaded to Cloudinary, then the local copy is deleted immediately
- **Error Handling** — centralized via `ApiError` and `asyncHandler` wrapper, consistent error shape across all endpoints

---

## Author

**Jai Pandey**  
B.Tech, Computer Science and Engineering, JSSATE Noida
