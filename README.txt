ASCG DIGITAL - REAL ESTATE AI ASSISTANT
=======================================

WHAT'S INCLUDED
- index.html: portfolio landing page + AI chat widget
- api/chat.js: secure Vercel serverless backend that calls the OpenAI Responses API
- package.json: project metadata

IMPORTANT
The chat widget is connected to a real AI backend only after deployment with an OpenAI API key.
The API key must NEVER be placed in index.html or any browser-side JavaScript.
OpenAI API billing is separate from ChatGPT subscriptions.

DEPLOY TO VERCEL
1. Extract this ZIP into a folder.
2. Go to https://vercel.com/new and import the project from a Git repository, OR use Vercel CLI from this folder:
   npm install -g vercel
   vercel
3. In Vercel Dashboard, open Project > Settings > Environment Variables.
4. Add:
   Name: OPENAI_API_KEY
   Value: your secret OpenAI API key
   Environment: Production, Preview, Development as needed
5. Optional environment variable:
   Name: OPENAI_MODEL
   Value: gpt-5.5
6. Redeploy the project after adding environment variables.
7. Open the deployed URL and test the chat bubble at the bottom-right.

LOCAL DEVELOPMENT
- Install Node.js LTS.
- Install Vercel CLI: npm install -g vercel
- From this folder run: vercel dev
- Add OPENAI_API_KEY to a local .env file (never commit it):
  OPENAI_API_KEY=your_secret_key
  OPENAI_MODEL=gpt-5.5
- Open the localhost URL printed by Vercel CLI.

AI BEHAVIOUR / LIMITATIONS
- The assistant can understand natural-language buyer questions and guide qualification.
- It is explicitly instructed not to invent live properties, prices, availability or appointments.
- Listings on the existing page are illustrative demo data only.
- It does not save leads to a CRM, book a real calendar slot, or send WhatsApp messages yet.
- WhatsApp needs a separate WhatsApp Business Platform integration and webhook; this ZIP adds the website chat only.
- Add abuse protection/rate limiting and privacy notice before using with public customer traffic.

OPENAI API
Uses POST https://api.openai.com/v1/responses from the server-side Vercel function.
Official docs: https://developers.openai.com/api/docs/quickstart
