# Argon Labs

Argon Labs (formerly Xyron) is an AI organization founded by developer **Y8R1** with Claude, focused on next-gen artificial intelligence.

- **Cerium 2** is our chatbot, formerly called NOVA 1.2. It runs in your browser and has three modes: **Quick** (instant answers, math, games, web search across 30 online sources), **Thinking** (step-by-step reasoning, writing and code) and **Vision** (simple vector drawings, in beta: it makes many mistakes and doesn't understand many things).

Website: https://y8r1.github.io/Argon-Labs/ · Chat with Cerium 2: https://y8r1.github.io/Argon-Labs/cerium/ · Information: https://y8r1.github.io/Argon-Labs/info/

Contact Y8R1 on TikTok: https://www.tiktok.com/@y8r1.am

## Project layout

```
index.html        landing page
cerium/index.html the Cerium 2 chatbot (single file: UI + brain)
info/index.html   common questions, and how Cerium 2 compares with NOVA 1.2
assets/           logo and font (Be Vietnam Pro, SIL Open Font License)
```

Cerium 2 has no server.

- **Quick mode** is hand-written rules and knowledge in JavaScript inside `cerium/index.html`. When it doesn't know something it looks it up in free online sources such as Wikipedia, Open-Meteo and a dictionary. The question is sent to those sites. This can be turned off in Settings.
- **Thinking mode** runs [Qwen3 1.7B](https://huggingface.co/Qwen/Qwen3-1.7B), an open model by Alibaba's Qwen team (Apache 2.0), on the visitor's own device with [WebLLM](https://github.com/mlc-ai/web-llm). It needs WebGPU and a one-time download of about 1 GB. Chats are not sent to an AI server.
- **Code** runs in a sandboxed frame: JavaScript directly, Python with [Pyodide](https://pyodide.org).

Visitors can't train Cerium 2 or change its answers for anyone else. "Flag mistake" saves a note in the visitor's own browser.
