# cvweb: AI chat CV

![Next.js](https://img.shields.io/badge/Next.js-14-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-Vercel_AI_SDK-4285F4?logo=googlegemini&logoColor=white)

A CV site built around a chat window. Visitors ask questions and an AI "digital twin" answers in the first person, as me, based on a system prompt that holds my background. Answers stream in from Google Gemini through the Vercel AI SDK. When a conversation finishes, the app can send me a copy on Telegram.

The interface and the assistant's answers are in Turkish.

**Status:** not hosted right now, so there is no live demo. It runs locally with the steps below.

## How it works

```
Browser (useChat)  ──POST /api/chat──►  app/api/chat/route.ts
                                          │  system prompt from lib/target-config.ts
                                          │  streamText() → Gemini
                    ◄──── streamed reply ──┤
                                          ├─ onFinish: append to chat-logs.txt, send Telegram message
                                          └─ onError:  append to error-logs.txt, send Telegram alert
```

- **Chat UI** (`components/ChatInterface.tsx`): uses `useChat` from the AI SDK, shows suggested starter questions, and renders the streamed answer.
- **API route** (`app/api/chat/route.ts`): builds the system prompt, calls `streamText` with `@ai-sdk/google`, and maps provider errors (rate limit, bad key, missing model, safety block) to a readable message for the visitor.
- **Persona** (`lib/target-config.ts`): one base prompt with my background and tone rules. The prompt tells the assistant to say it is an AI in its first reply and to point to my email instead of guessing when it does not know something. A `?t=` query parameter selects an extra prompt and a different set of suggested questions for a specific audience; unknown values fall back to the default.
- **Telegram** (`lib/telegram.ts`): fire-and-forget call to the Bot API. If the token or chat ID is missing, it does nothing, and a Telegram failure never breaks the chat.
- **Sidebar** (`components/Sidebar.tsx`): contact details, LinkedIn link and a download link for the PDF CV in `public/cv.pdf`.

Conversation and error logs are written to `chat-logs.txt` and `error-logs.txt` in the project root. Both files are in `.gitignore`.

## Tech stack

- Next.js 14 (App Router), React 18, TypeScript
- Vercel AI SDK (`ai`, `@ai-sdk/google`), Google Gemini (default model `gemini-2.5-flash`)
- Tailwind CSS, lucide-react icons
- Telegram Bot API for notifications

## Run locally

Requires Node.js 18.17 or newer (Next.js 14).

```bash
npm install
cp .env.local.example .env.local   # then fill in the values
npm run dev                        # http://localhost:3000
```

Environment variables (see `.env.local.example`):

| Variable | Required | Purpose |
| --- | --- | --- |
| `GOOGLE_GENERATIVE_AI_API_KEY` | Yes | Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey) |
| `GEMINI_MODEL` | No | Overrides the default model `gemini-2.5-flash` |
| `TELEGRAM_BOT_TOKEN` | No | Telegram bot token; notifications are off if empty |
| `TELEGRAM_CHAT_ID` | No | Chat that receives the notifications |

`test-api.mjs` lists the Gemini models your key can use:

```bash
GOOGLE_GENERATIVE_AI_API_KEY=your-key node test-api.mjs
```

## Project structure

```
app/api/chat/route.ts       chat endpoint, streaming, error handling, logging
app/page.tsx                page layout (sidebar + chat)
components/ChatInterface.tsx
components/Sidebar.tsx
lib/target-config.ts        system prompt and per-audience settings
lib/telegram.ts             Telegram notifier
public/cv.pdf               downloadable CV
```
