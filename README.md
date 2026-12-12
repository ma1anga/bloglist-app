# Bloglist App

Bloglist lets you save and share links to blog posts, browse what others have saved, and like or comment on posts. It uses React and Vite for the frontend, with an Express API backed by MongoDB.

## Run locally

Use Node.js 24 with npm and a running MongoDB instance.

1. Install dependencies from the repository root.

   ```sh
   npm run install:all
   ```

2. Create `server/.env` with these settings. Replace the example secret with your own random value. If you use a hosted MongoDB instance, use its connection string.

   ```dotenv
   PORT=3003
   MONGODB_URI=mongodb://127.0.0.1:27017/bloglist
   SECRET=replace-with-a-random-secret
   ```

3. Start the frontend and API from the repository root.

   ```sh
   npm run dev
   ```

   Open [http://localhost:5173](http://localhost:5173). Vite forwards API requests to port `3003`.

## Create your first account

With the app running, create a local account through the API.

```sh
curl -X POST http://localhost:3003/api/users \
  -H 'Content-Type: application/json' \
  -d '{"username":"demo","name":"Demo User","password":"demo-password"}'
```

Select **login** in the app and sign in with those credentials to add your first blog.
