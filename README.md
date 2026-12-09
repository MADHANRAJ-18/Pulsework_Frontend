# PulseWorks AI – Frontend

React, Vite, and Tailwind CSS frontend for the PulseWorks AI team collaboration and task management platform.

## Tech Stack

- **Framework & Build**: React 19, Vite
- **Routing**: React Router DOM
- **HTTP & Real-Time**: Axios (`withCredentials: true`), Socket.IO Client
- **Forms & Validation**: React Hook Form, Zod
- **Styling & Icons**: Tailwind CSS, Lucide React

## Folder Structure

```text
frontend/
├── src/
│   ├── components/    # ProtectedRoute, StatusBadge, EmptyState
│   ├── context/       # AuthContext, SocketContext
│   ├── hooks/         # useAuth
│   ├── layouts/       # Responsive AppLayout (sidebar + mobile drawer)
│   ├── pages/         # Login, Register, Dashboard, Tasks, TaskForm, TaskDetails, Users, Profile, Messages, Settings
│   ├── services/      # Axios API client and endpoint wrappers
│   ├── utils/         # Formatters and 5 MB attachment validation
│   ├── App.jsx
│   └── main.jsx
└── vite.config.js     # Proxies /api and /socket.io to http://localhost:5000
```

## Setup

1. Install dependencies:
   ```powershell
   npm install
   ```

2. Optional environment variables (`.env` — by default Vite proxies `/api` and `/socket.io` to `http://localhost:5000`):
   ```env
   VITE_API_URL=/api
   VITE_SOCKET_URL=/
   ```

3. Start the development server:
   ```powershell
   npm run dev
   ```

4. Build for production:
   ```powershell
   npm run build
   ```
