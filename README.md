# Clinic Booking Assistant (n8n + Google Gemini + Google Sheets)

An AI chat assistant for a dental clinic, built in [n8n](https://n8n.io). It answers patient questions (timings, prices, address, services) from an FAQ sheet, checks which appointment slots are free, and books appointments straight into Google Sheets. No database or backend code needed.

Example clinic: **SmileCare Dental Clinic, Pune**

---

## Features

- **Answers FAQs from a sheet:** timings, prices, address and services come only from your FAQ sheet, so the bot never makes them up.
- **Checks availability:** looks at existing bookings before offering a slot.
- **Books appointments:** adds a new row (name, phone, date, time, service, status) only after the patient confirms the exact date and time.
- **Understands dates:** knows today's date, so "book me for Saturday" becomes an exact date (DD-MM-YY).
- **Remembers the conversation:** keeps the last 20 exchanges per chat session.
- **Speaks the patient's language:** replies in English, Hindi or Hinglish, in short, friendly 2–3 line messages.
- **Built-in safety rules:** never gives medical advice and never promises anything not in the FAQ. Hands off to the clinic team when it can't help or the patient is upset.

---

## How it works

```
Chat message ──► AI Agent (Google Gemini)
                    │
                    ├── Simple Memory (last 20 exchanges per session)
                    ├── Tool: Read FAQ        → Google Sheets (FAQ tab)
                    ├── Tool: Check_Bookings  → Google Sheets (bookings tab)
                    └── Tool: Make Booking    → Google Sheets (adds a row to the bookings tab)
```

| Node | Purpose |
|------|---------|
| When chat message received | Chat trigger: starts the workflow for each patient message |
| AI Agent | Decides what to do and which tool to use, then writes the reply |
| Google Gemini Chat Model | The language model behind the agent |
| Simple Memory | Keeps conversation history per chat session |
| Read FAQ | Reads clinic info from the `FAQ` sheet |
| Check_Bookings | Reads existing appointments from the `bookings` sheet |
| Make Booking | Adds a new appointment to the `bookings` sheet |

---

## Google Sheet setup

Create one spreadsheet (for example `Clinic_Bot`) with two tabs:

### 1. `FAQ` tab
Any question/answer layout works, for example:

| Question | Answer |
|----------|--------|
| What are your timings? | Mon–Sat 10:00 AM – 8:00 PM, Sunday closed |
| How much is a consultation? | ₹300 |
| Where are you located? | ... |

### 2. `bookings` tab
Use these exact column headers (they're case-sensitive):

| Name | Phone | Date | time | Services | Status |
|------|-------|------|------|----------|--------|
| Riya | 9876543210 | 05-12-26 | 6:00 PM | Consultation | Confirmed |

Dates are stored as **DD-MM-YY**.

---

## Installation

1. **Import the workflow**
   In n8n, go to **Workflows → Import from File** and select `Clinic_Booking_Assistant.json`.

2. **Add credentials**
   - **Google Gemini (PaLM) API**: get an API key from [Google AI Studio](https://aistudio.google.com/).
   - **Google Sheets OAuth2**: connect the Google account that owns the spreadsheet.

3. **Point the Sheets tools at your spreadsheet**
   In **Read FAQ**, **Check_Bookings** and **Make Booking**, select your spreadsheet and the correct tab.

4. **Choose a Gemini model** in the *Google Gemini Chat Model* node.

5. **Customize the agent**
   Edit the system message in the **AI Agent** node to change the clinic name, tone, languages or rules.

6. **Test it**
   Click **Open chat** in n8n and try:
   - "What time do you open on Saturday?"
   - "Book me an appointment on Saturday at 6 PM. My name is Riya, phone 9876543210."

7. **Publish** the workflow when you're happy with it.

---

## Example conversation

> **Patient:** What time do you open on Saturday?
> **Bot:** We're open on Saturday from 10:00 AM to 8:00 PM. Would you like to book a slot?
>
> **Patient:** Yes, 6 PM please. Name Riya, phone 9876543210.
> **Bot:** 6:00 PM on Sat, 05-12-26 is free. Shall I confirm it for Riya (9876543210)?
>
> **Patient:** Yes
> **Bot:** Done! Your appointment is confirmed for 05-12-26 at 6:00 PM. See you soon!

*(Illustrative only. Actual replies depend on your FAQ and bookings data.)*

---

## Notes and limitations

- The workflow uses n8n's built-in **chat trigger**. To run it on WhatsApp, swap the trigger for a WhatsApp/Twilio trigger and add a node that sends the reply back.
- **Simple Memory** is stored inside n8n and resets when n8n restarts. For production, use Postgres or Redis chat memory instead.
- If a chat session ever gets stuck with Gemini errors, start a new chat session.
- Booking checks depend on the AI reading the sheet correctly. Review bookings regularly.

---

## Tech stack

- [n8n](https://n8n.io): workflow automation
- [Google Gemini](https://ai.google.dev/): language model
- [Google Sheets](https://sheets.google.com): FAQ and bookings storage

---

## License

MIT
