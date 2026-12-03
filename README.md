# Tripwrap beta onboarding (n8n)

An n8n workflow that onboards beta testers for **Tripwrap**, a product that turns your trips into personal travel stats. It takes a signup from the landing page, stores it, decides whether the person gets one of 50 founding-member spots, writes a personal AI welcome email and alerts the founder in Telegram. No manual work per signup.

![Workflow run](demo.gif)

*A real test run: signup comes in through the webhook, is saved to Supabase, counted, routed as a founding member, gets an AI-written welcome email and triggers a Telegram alert.*

![Workflow](Workflow.png)

## What it does

1. **Webhook** receives a signup from the landing page form (`POST /tripwrap-beta`) with `name`, `email`, `source` and `travel_frequency`.
2. **Save signup** writes the person to the `beta_users` table in Supabase.
3. **Count members** reads the table to find the signup's number.
4. **Prepare data** (Code node) builds one clean record and flags `founding = true` for the first 50 signups.
5. **If** splits the flow:
   - **Founding member:** **AI welcome** (OpenAI, gpt-4o-mini) writes a short personal welcome based on how often the person travels and where they found Tripwrap, then **Welcome email** sends it from Gmail with an invite to the private Telegram beta chat.
   - **Spots taken:** **Waitlist email** tells the person they are on the waitlist for the next wave.
6. **Notify founder** sends a Telegram message with the signup number, name, travel frequency, source and founding status.

## Why

- Every beta tester gets an instant, personal welcome instead of a generic auto-reply.
- The founding-member limit (50) is enforced automatically, with a clear waitlist path.
- The founder sees every signup in real time and can follow up personally.

## Stack

n8n, Supabase (Postgres), OpenAI (gpt-4o-mini), Gmail, Telegram Bot API, webhook from a landing page built with Lovable / Vercel.

## Run it yourself

1. In n8n: **Import JSON** and choose `tripwrap-beta-onboarding.json`.
2. Create a Supabase table:

   ```sql
   create table beta_users (
     id bigint generated always as identity primary key,
     created_at timestamptz default now(),
     name text,
     email text,
     source text,
     travel_frequency text
   );
   ```

3. Connect credentials: Supabase, OpenAI, Gmail (OAuth2) and a Telegram bot.
4. Replace the placeholders: `YOUR_TELEGRAM_CHAT_ID` in **Notify founder** and `https://t.me/+YOUR_INVITE_LINK` in **Welcome email**.
5. Activate the workflow and send a test request:

   ```bash
   curl -X POST https://<your-n8n>/webhook/tripwrap-beta \
     -H "Content-Type: application/json" \
     -d '{"name":"Anna","email":"anna@example.com","source":"LinkedIn","travel_frequency":"monthly"}'
   ```

## Ideas for next steps

- Skip duplicates: check if the email already exists before saving.
- Count rows with a Supabase `count` query instead of loading all rows.
- Day-3 follow-up email asking for the first piece of feedback.

---

Built by [Ievgen Sokolskyi](https://www.linkedin.com/in/ievgen-sokolskyi-a95378185/).
