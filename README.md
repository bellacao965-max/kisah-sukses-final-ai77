FINAL UI4 HYBRID PRO - READY FOR RENDER

Instructions:
1. Upload this project to GitHub or upload ZIP to Render.
2. In Render environment variables, set either GROQ_API_KEY or OPENAI_API_KEY (GROQ preferred).
3. Build command: npm install
4. Start command: npm start
5. Visit /health to confirm.

Notes:
- Server prefers GROQ SDK; if unavailable it will fallback to OpenAI HTTP.
- Keep DEFAULT_MODEL in .env to change default model.
