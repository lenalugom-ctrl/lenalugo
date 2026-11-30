# LENA LUGO (iteration 1, mock data)
`npm install && cp .env.example .env && npm run dev`
Built: shell, separate coach/client layouts, coach dashboard, client home, workout builder (local state), ES/EN switch.
Placeholders: all other modules. Not implemented: auth, payments, Supabase queries, PWA service worker, video uploads.
Security: frontend uses the anon key only; RLS draft in supabase/schema.sql; client invites via a server-side function.
