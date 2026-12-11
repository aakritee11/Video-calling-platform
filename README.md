# 📹 Video Calling Platform

A browser-based video calling application with meeting links, real-time chat, and user authentication. Built using **React, Node.js, Socket.IO, and WebRTC**, the platform enables users to create or join meetings and communicate through peer-to-peer audio and video.

## 🚀 Live Demo

[View Live Demo](https://videocallsfrontend.onrender.com/)

## 📸 Screenshots

<!-- Add your screenshots to the screenshots/ folder -->

### Home Page
![Landing Page](./Screenshots/LandingPage.png)

### Auth Page
![Auth Page](./Screenshots/authPage.png)

### Calling Interface
![Calling Page](./Screenshots/callingPage.png)

## ✨ Features

- Create or join a call by entering a meeting code.
- Join a call as a guest or sign in to access the meeting screen.
- Toggle your camera and microphone, and share your screen where supported.
- Exchange messages with other people in the call.
- Register and log in with an account. Passwords are hashed before storage.
- View meeting activity through the history screen.

### 🔒 Permissions & Connectivity

Camera, microphone, and screen sharing require browser permission. WebRTC calls work best on localhost or a secure HTTPS origin. The current peer configuration uses Google's public STUN server; no TURN server is configured.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| **Frontend** | React 19, Vite, React Router, Material UI, Axios, Socket.IO Client |
| **Backend** | Node.js (ES modules), Express, Socket.IO |
| **Database** | MongoDB through Mongoose |
| **Calling** | WebRTC (`RTCPeerConnection`) |

## 📁 Project Structure

```text
Video-Calling-Platform/
│
├── Backend/
│   ├── app.js
│   └── src/
│       ├── controllers/       # User and real-time call handlers
│       ├── models/            # Mongoose user and meeting models
│       └── routes/            # User API routes
│
└── Frontend/
    └── video-calling-app/
        ├── public/
        ├── src/
        │   ├── components/
        │   ├── pages/
        │   └── environment.js
        ├── package.json
        └── vite.config.js
```

- `Backend/app.js` — Express and Socket.IO server entry point.
- `Backend/src/controllers/` — User and real-time call handlers.
- `Backend/src/models/` — Mongoose user and meeting models.
- `Backend/src/routes/` — User API routes.
- `Frontend/video-calling-app/` — Vite and React application.

**Note:** The `Frontend/package.json` file at the top of the frontend folder does not define the Vite scripts. Run frontend commands from `Frontend/video-calling-app`.

## 📋 Requirements

- Node.js and npm
- A MongoDB instance, local or hosted
- A modern browser with WebRTC support

## ⚙️ Getting Started

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Video-Calling-Platform
```

### 2. Install backend dependencies

```bash
cd Backend
npm install
```

### 3. Configure the backend

Create `Backend/.env` and add:

```env
CONNECTION_STRING=mongodb://127.0.0.1:27017/video-calling-platform
PORT=8000
```

### 4. Start the backend

From `Backend`, run:

```bash
npm run dev
```

The server connects to MongoDB before listening.

**Health endpoint:** `http://localhost:8000/`

### 5. Install and start the frontend

Open a second terminal:

```bash
cd Frontend/video-calling-app
npm install
npm run dev
```

### 6. Open the application

Open the local URL printed by Vite, usually:

`http://localhost:5173`

The frontend points to the deployed backend by default. To use your local server, edit `Frontend/video-calling-app/src/environment.js` and set the URL to:

`http://localhost:8000`

**Additional configuration notes:**

- `PORT` is optional; the server defaults to `8000`.
- The backend configuration also includes `USERNAME` and `PASSWORD` variables, but the current application code does not read them.

## 📜 Available Scripts

### Frontend

Run these commands from `Frontend/video-calling-app`:

| Command | Description |
|---|---|
| `npm run dev` | Start Vite |
| `npm run build` | Build frontend into `dist/` |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run ESLint |

### Backend

Run these commands from `Backend`:

| Command | Description |
|---|---|
| `npm run dev` | Start backend with Nodemon |
| `npm start` | Start backend with Node.js |

## 🔗 API Routes

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/users/login` | Log in with a username and password |
| `POST` | `/api/v1/users/register` | Register an account |
| `GET` | `/api/v1/users/get_all_activity?token=...` | Request meeting activity for a token |
| `POST` | `/api/v1/users/add_to_activity` | Add a meeting code to activity |

The root route, `GET /`, returns a server status response.

Socket.IO handles:
- Call signaling
- Participant arrival and departure
- In-call chat

## 🌐 Deployment Configuration

The frontend backend URL is hard-coded in `src/environment.js`. It currently points to the hosted API.

For another deployment:
- Update this URL to the deployed backend origin.
- Configure the Socket.IO CORS origin in `Backend/src/controllers/socketManager.js` to match the frontend domain.
- The Express CORS policy currently allows all origins.

## 📝 Notes & Limitations

- The frontend route `/:url` represents a meeting code.
- The landing page also links to a guest meeting.
- User tokens are stored in browser `localStorage` after login.
- MongoDB is required for the server to start.
- Call signaling and chat are handled in server memory and are not persisted.
- Meeting history endpoints are present in the project; verify them before relying on history in a deployment.
- The current peer configuration uses Google's public STUN server. No TURN server is configured.

## 🔮 Future Improvements

- Add a TURN server for more reliable connections across restrictive networks.
- Persist meeting messages and chat history in MongoDB.
- Improve meeting history and activity tracking.
- Add stronger meeting access controls and participant management.
- Improve connection handling and reconnection when participants lose network connectivity.

## 📬 Contact

**Aakriti Tamang**

- GitHub: [my github](https://github.com/aakritee11)
- LinkedIn:[my linkedIn](https://www.linkedin.com/in/aakriti-tamang-ab7728381/)
