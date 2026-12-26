# Mega AI Chat

A lightweight, ChatGPT-style chat app that runs in the browser. Messages are saved in `localStorage`, and a serverless function talks to the OpenAI API so your API key never reaches the client.

> **Note:** The hosted demo is currently offline. Deploy your own copy to Vercel in a few steps — see [Deploy to Vercel](#deploy-to-vercel).

---

## Features

- Clean chat UI with user and bot message bubbles
- Typing indicator and smooth auto-scroll
- Send with the button or the **Enter** key
- Chat history persists across reloads using `localStorage`
- Serverless `/api/chat` endpoint powered by OpenAI `gpt-4o-mini`
- Mobile-friendly layout

---

## Tech Stack

- **Frontend:** HTML, CSS, vanilla JavaScript (no framework or build step)
- **Backend:** Vercel serverless function (`api/chat.js`)
- **AI:** OpenAI Chat Completions API

---

## How It Works

1. The user types a message. The frontend renders it and saves it to `localStorage`.
2. The frontend sends a `POST` request to `/api/chat` with `{ prompt }`.
3. `api/chat.js` calls the OpenAI API with the server-side `OPENAI_API_KEY`.
4. The reply is returned as `{ reply }` and rendered as a bot message.

---

## Run Locally

**Prerequisites:** Node.js and the [Vercel CLI](https://vercel.com/docs/cli).

```bash
npm install

# create a .env file with your OpenAI key
# OPENAI_API_KEY=your_api_key_here

npx vercel dev
```

---

## Deploy to Vercel

1. Import this repository in Vercel.
2. In **Project Settings → Environment Variables**, add `OPENAI_API_KEY`.
3. Deploy. `vercel.json` routes `/api/*` to the serverless function and everything else to `index.html`.

---

## Project Structure

```text
api/chat.js      # Serverless function that calls OpenAI
index.html       # Chat UI
script.js        # Frontend logic and localStorage history
manifest.json    # Web app manifest
vercel.json      # Routing rules
```

---

## Security

- The OpenAI key is read only on the server from `process.env.OPENAI_API_KEY`.
- Never commit your `.env` file.
