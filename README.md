# Lead Intake Qualifier

An n8n workflow that sorts new leads. Plain rules decide who is worth a call. AI writes the words. Nothing is ever sent. Every reply is a draft for a person to read first.

**Demo video:** https://www.loom.com/share/4844db10194a48339c9454d72dfb0578

## The problem

A small business gets form leads all day. Someone has to read each one, check the budget, look up the company and write a first reply. That is slow, and the good leads wait in the pile.

## What it does

1. A lead fills in a web form: name, email, phone, company, company website, budget and what they need.
2. The workflow checks Airtable for the same email. If it is already there, it skips the lead and sends me a Telegram message.
3. If the budget is under 10,000, it saves the lead as "not qualified" and stops. No AI is used.
4. If the budget is 10,000 or more, it opens the company website and cleans the page down to plain text.
5. Gemini reads the lead and the website text. It writes a short summary, a one sentence company note and a draft reply.
6. A Code node scores the lead out of 100 with plain rules. The score sets the priority: Hot, Warm or Cold.
7. The lead is saved to Airtable with the score, priority and notes. Only Hot leads get the draft reply saved.
8. I get a Telegram message. For Hot leads it says HOT LEAD and shows the draft reply, marked "not sent".
9. If the AI step fails, the lead is still saved, marked "AI Summary Failed", and I get a Telegram message.

## How the score works

| Rule | Points |
|---|---|
| Budget 50,000 or more | 40 |
| Budget 25,000 or more | 30 |
| Budget 10,000 or more | 20 |
| They gave a phone number | 10 |
| The website gave real information | 10 |
| Words like "urgent", "asap", "this month" | 20 |
| Words like "automate", "workflow", "CRM" | 20 |

60 or more is Hot. 40 to 59 is Warm. Below 40 is Cold. The keyword rules add points once each, however many words match.

## Design choices

- **Rules decide, AI writes.** Budget, score and priority come from plain rules I can read. The AI only writes the summary, the note and the draft.
- **The AI only uses what it is given.** If the website gave nothing, the note says "No website info" and the lead gets no website points.
- **Website text is treated as data.** The prompt tells the AI to ignore any instructions found inside a page.
- **Failures stay visible.** A failed AI step is saved as a row and I get a message. The lead is never lost.
- **Nothing leaves without a person.** Drafts are saved. They are never sent.
- **Duplicates are handled.** Leads are matched by email, ignoring capital letters.

## Problems I hit

- My portfolio website returned only my name. It builds its text with JavaScript, so n8n sees almost nothing. The workflow correctly said "No website info" and did not guess.
- Some website fetches fail or return nothing. I set that step to keep going when it errors, so one dead website does not stop the whole run.

## Tools

n8n, Airtable, Gemini (`gemini-3.5-flash-lite`), Telegram.

## Setup

1. Import `workflows/lead-intake-qualifier.json` into n8n.
2. Connect your own Gemini, Airtable and Telegram credentials.
3. Replace `YOUR_TELEGRAM_CHAT_ID` in the Telegram nodes with your own chat ID.
4. In each Airtable node, pick your own base and table.
5. Create an Airtable table called Lead Contacts with these columns: First Name, Last Name, Email, Phone, Company, Budget (number), Notes, Qualification, Message, Website, Company Note, Score (number), Priority, Draft Reply.

## Limits

- Websites that load their text with JavaScript give little or no text, so the note says "No website info".
- The workflow opens whatever website address is typed into the form. In real use I would add checks first.
- The score uses simple keywords. It does not understand meaning.
- Leads are matched by email only. A lead who uses a new email is treated as new.
- Leads under the budget are saved but get no Telegram message.
- Never send these drafts to real people without reading and editing them first.
