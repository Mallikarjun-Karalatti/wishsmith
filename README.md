# Wishsmith

Wishsmith turns a description of the recipient, occasion, budget, and location into thoughtful gift suggestions.

## Requirements

- Node.js 20.19 or newer
- An API key and compatible chat-completions provider

## Run locally

1. Install dependencies:

   ```sh
   npm install
   ```

2. Set `AI_KEY`, `AI_URL`, and `AI_MODEL` in your shell to match your AI provider. Keep `AI_KEY` private; do not commit credentials.

3. Start the frontend and API server:

   ```sh
   npm start
   ```

4. Open the Vite URL printed in the terminal (usually `http://localhost:5173`).
