# Real-Time Collaborative Code Editor

A web-based **Real-Time Collaborative Code Editor** that allows multiple users to work on the same code in a shared room. Users can create a room, invite others using a Room ID, and collaborate on code simultaneously.

Built using React, Node.js, Express, Socket.IO, and CodeMirror.

## Features

- **Create a Room:** Generate a unique Room ID for a new coding session.
- **Join a Room:** Join an existing session using its Room ID and username.
- **Real-Time Code Collaboration:** Changes made by one user are broadcast to other users in the same room.
- **Live User List:** View the users currently connected to the room.
- **Room ID Sharing:** Copy and share the Room ID with other participants.
- **JavaScript Execution:** Run JavaScript code directly from the editor and view the output.
- **Syntax Highlighting:** CodeMirror provides a code-editing interface with JavaScript syntax highlighting.
- **Connection Notifications:** Get notifications when participants join or leave a room.
- **No Login Required:** Join or create a room using a username.

## Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| JavaScript | Application logic |
| Node.js | Backend runtime |
| Express.js | Server-side application |
| Socket.IO | Real-time communication |
| CodeMirror 5 | Code editor |
| React Router | Client-side navigation |
| UUID | Unique room ID generation |
| React Hot Toast | Notifications |
| React Avatar | User avatars |
| CSS | User interface styling |

## Project Structure

```text
realtime-code-editor/
│
├── public/
│
├── src/
│   ├── components/
│   │   ├── Client.js
│   │   └── Editor.js
│   │
│   ├── pages/
│   │   ├── Home.js
│   │   └── EditorPage.js
│   │
│   ├── Actions.js
│   ├── App.js
│   ├── App.css
│   ├── index.js
│   ├── index.css
│   └── socket.js
│
├── server.js
├── package.json
├── package-lock.json
├── .gitignore
└── README.md
```

## Getting Started

Follow these instructions to run the project on your local machine.

### 1. Clone the Repository

```bash
git clone https://github.com/deepakkabi/realtime-code-editor.git
```

### 2. Navigate to the Project Directory

```bash
cd realtime-code-editor
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory:

```env
REACT_APP_BACKEND_URL=http://localhost:5000
```

This tells the React frontend where to connect to the Socket.IO backend.

### 5. Start the Backend Server

Open a terminal and run:

**Windows PowerShell:**

```powershell
$env:HOST="0.0.0.0"
$env:PORT="5000"
npm run server:dev
```

**Linux / macOS:**

```bash
HOST=0.0.0.0 PORT=5000 npm run server:dev
```

The backend server will run on port `5000`.

### 6. Start the Frontend

Open another terminal in the project directory:

```bash
npm run start:front
```

Open your browser:

```text
http://localhost:3000
```

The application should now be running locally.

## How to Use

1. Open the application in your browser.
2. Enter your username.
3. Click **New Room** to generate a unique Room ID.
4. Share the Room ID with other participants.
5. Other users can enter the same Room ID and their usernames to join.
6. Once connected, all participants can edit code in the shared editor.
7. Click **Run JavaScript** to execute the current code and view its output.
8. Click **Copy Room ID** to share the room or **Leave** to exit.

## How It Works

The application uses Socket.IO to establish real-time communication between the frontend and backend.

- **Room Creation:** A unique Room ID is generated using UUID.
- **Room Joining:** Users connect to the Socket.IO server and join a room.
- **Code Synchronization:** When a participant modifies the code, the changes are sent to the server and broadcast to the other users in that room.
- **User Management:** The server maintains a mapping of connected socket IDs and usernames.
- **Disconnection Handling:** When a user leaves, the server notifies the remaining participants.
- **Code Execution:** JavaScript code is sent to the backend, executed using Node.js, and the output or error is returned to the editor.

## Available Scripts

| Command | Description |
|---|---|
| `npm install` | Install project dependencies |
| `npm run start:front` | Start the React development server |
| `npm run server:dev` | Start the backend using Nodemon |
| `npm run build` | Create a production frontend build |
| `npm run server:prod` | Start the production backend |
| `npm start` | Build the frontend and start the production server |

## Future Improvements

- Support for additional programming languages.
- Improved editor features and themes.
- Better handling of simultaneous code changes.
- Room access controls and session management.
- Code execution time limits and resource restrictions.
- Deployment to a cloud hosting platform.

## Security Note

The current backend executes submitted JavaScript code using Node.js child processes. This is intended for a trusted development environment. Do not expose the code execution endpoint to untrusted users or deploy it publicly without implementing proper sandboxing, resource limits, and security controls.

## Author

**Deepak Kumar Kabi**

- GitHub: [@deepakkabi](https://github.com/deepakkabi)
- Project Repository: [Real-Time Collaborative Code Editor](https://github.com/deepakkabi/realtime-code-editor)

---

If you find this project useful, consider giving the repository a ⭐ on GitHub!


