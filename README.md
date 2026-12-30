# ChatGPT Clone

A full-stack ChatGPT-style chat application. A React + Vite frontend talks to an
Express + MongoDB backend, which proxies prompts to a GPT-4o model and persists
every conversation as a thread. Authentication is handled by Clerk.

## Features

- Chat with a GPT-4o model, with Markdown and syntax-highlighted code responses
- Conversations saved as threads in MongoDB, scoped per signed-in user
- Sidebar to browse previous chats, switch between them, start a new chat, or delete a thread
- Sign-in / sign-up flows backed by Clerk (dark theme), with the chat UI gated behind auth

## Tech Stack

**Frontend** — React 18, Vite 7, React Router 7, Clerk (`@clerk/clerk-react`),
`react-markdown` + `rehype-highlight` + `highlight.js`, `react-spinners`, `uuid`

**Backend** — Node.js (ES modules), Express 5, Mongoose 9, CORS, dotenv

**Model** — `gpt-4o` via the GitHub Models inference endpoint
(`https://models.inference.ai.azure.com/chat/completions`)

## Project Structure

```
ChatGPT-main/
├── Backend/
│   ├── models/Thread.js      # Mongoose schema: thread + embedded messages
│   ├── routes/chat.js        # /api routes for threads and chat
│   ├── utils/openai.js       # Model request helper
│   ├── server.js             # Express app + MongoDB connection
│   └── package.json
└── Frontend/
    ├── src/
    │   ├── App.jsx           # Routes, shared state via MyContext
    │   ├── Sidebar.jsx       # Thread list, new chat, delete
    │   ├── ChatWindow.jsx    # Prompt input, reply rendering
    │   ├── Chat.jsx          # Message list with Markdown rendering
    │   ├── MyContext.jsx     # React context for app state
    │   ├── pages/sign-in.jsx
    │   ├── pages/sign-up.jsx
    │   └── main.jsx          # ClerkProvider bootstrap
    ├── vite.config.js
    └── package.json
```

## Prerequisites

- Node.js 18 or newer
- A MongoDB database (local or MongoDB Atlas)
- A Clerk application (publishable key)
- A GitHub personal access token with access to GitHub Models

## Getting Started

### 1. Clone and install

```bash
git clone <repository-url>
cd ChatGPT-main

cd Backend && npm install
cd ../Frontend && npm install
```

### 2. Configure environment variables

Create `Backend/.env`:

```env
MONGODB_URI=<your-mongodb-connection-string>
OPENAI_API_KEY=<your-github-models-token>
```

Create `Frontend/.env`:

```env
VITE_BACKEND_URL=http://localhost:8080
VITE_CLERK_PUBLISHABLE_KEY=<your-clerk-publishable-key>
```

> `.env` files are gitignored — never commit your keys.

### 3. Run the app

Start the backend (listens on port `8080`):

```bash
cd Backend
node server.js
```

Start the frontend in a second terminal (Vite dev server on port `5173`):

```bash
cd Frontend
npm run dev
```

Open http://localhost:5173, sign in, and start chatting.

## API Reference

All routes are mounted under `/api`.

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/thread?userId=<id>` | List the user's threads, newest first |
| `GET` | `/api/thread/:threadId` | Get all messages in a thread |
| `DELETE` | `/api/thread/:threadId` | Delete a thread |
| `POST` | `/api/chat` | Send a message and get the model's reply |

`POST /api/chat` body:

```json
{
  "threadId": "uuid-v1-string",
  "message": "Your prompt",
  "userId": "clerk-user-id"
}
```

Response:

```json
{ "reply": "The assistant's answer" }
```

If the thread does not exist it is created, and its title is set to the first message.

## Data Model

```js
Thread {
  threadId: String,   // unique, generated client-side (uuid v1)
  userId:   String,   // Clerk user id
  title:    String,   // defaults to "New Chat"
  messages: [{
    role:      "user" | "assistant",
    content:   String,
    timestamp: Date
  }],
  createdAt, updatedAt
}
```

## Available Scripts

**Frontend**

| Script | Description |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Build for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

**Backend**

The backend has no npm start script; run it with `node server.js`.

## Notes

- Each request to `/api/chat` sends only the latest message to the model, not the
  full thread history, so replies are not context-aware across turns yet.
- The chat routes trust the `userId` sent by the client; verifying the Clerk
  session token on the server would be the next step for production use.
