# WhatsApp AI Email Agent

![tests](../../actions/workflows/tests.yml/badge.svg)
![python](https://img.shields.io/badge/python-3.12-blue)
![license](https://img.shields.io/badge/license-MIT-green)

Control an AI email assistant from WhatsApp. Send a text or voice note like "Email all Pending leads about the December offer". The agent drafts the email with Claude, asks for your approval on WhatsApp, sends it with safe delays, updates your Google Sheet, and reports back.

Quick start: copy `.env.example` to `.env`, fill in `prompts/business_profile.md`, import `sample_contacts.csv` into a Google Sheet, then follow Setup below.

You text instructions to a WhatsApp number. The agent reads your contact sheet, drafts the email with Claude, shows you a preview, waits for your approval, sends with safe delays, updates the sheet, and reports back on WhatsApp.

## How it works

```
You (WhatsApp text or voice)
   -> Meta WhatsApp Cloud API -> POST /webhook (FastAPI)
        -> Claude turns your words into a structured plan (filter, kind, schedule)
        -> Python picks the recipients from the sheet (the model never touches the sheet)
        -> Claude drafts the email -> preview + Approve/Cancel buttons on WhatsApp
   You tap Approve
        -> per-contact personalization, SMTP send, random delay between emails
        -> Status and Last Contacted written back to the sheet
        -> delivery report on WhatsApp
```

Files you edit:

- `prompts/business_profile.md`: who you are, what you sell, tone, signature
- `prompts/templates/*.md`: guidance per email type (marketing, follow_up, reminder, custom)
- `prompts/*_system.md`: the instruction prompts for Claude
- `.env`: keys and limits
- `app/config.py`: the `STATUS_AFTER` map (which Status each email type writes)

Prompts load on every call, so edits apply without a restart.

## Sheet format

One header row. Required columns: `Name`, `Email`, `Status`. Optional: `Region`, `Notes`. `Last Contacted` is added automatically if missing.

| Name | Email | Region | Status | Notes | Last Contacted |
|---|---|---|---|---|---|
| Rahim Khan | rahim@example.com | Dhaka | Pending | asked about pricing | |

Statuses `Unsubscribed`, `Bounced`, and `Do Not Contact` are never emailed. Change the list with `EXCLUDED_STATUSES`.

## Setup

### 1. WhatsApp Cloud API

1. Create an app at developers.facebook.com (type Business) and add the WhatsApp product.
2. Open WhatsApp > API Setup. Copy the Phone number ID into `WHATSAPP_PHONE_NUMBER_ID`.
3. Add your own number as a recipient there. Until your business is verified, the test number can only message numbers on that list.
4. Create a permanent token: Business Settings > System Users > add a user > assign the app > generate a token with `whatsapp_business_messaging` and `whatsapp_business_management`. Put it in `WHATSAPP_TOKEN`. The temporary token on the API Setup page expires in 24 hours.
5. App Settings > Basic > copy the App secret into `WHATSAPP_APP_SECRET`.
6. Pick any random string for `WHATSAPP_VERIFY_TOKEN`.
7. Set `OWNER_NUMBER` to your number in digits, with country code and no plus.
8. After you deploy (step 6), open WhatsApp > Configuration. Set the Callback URL to `https://YOUR-DOMAIN/webhook` and the Verify token to your string. Then subscribe to the `messages` field.

Meta changes API versions often. `GRAPH_VERSION` defaults to `v26.0`. If you get a version error, set it to the latest version in Meta's Graph API changelog, or leave it blank.

### 2. Google Sheet

1. Create a Google Cloud project, enable the Google Sheets API, and create a Service Account.
2. Create a JSON key for it. Save it as `secrets/google.json`, or paste the whole JSON on one line into `GOOGLE_SERVICE_ACCOUNT_JSON` if your host has no file mounts.
3. Share your sheet with the service account email (it ends in `iam.gserviceaccount.com`) as Editor.
4. Copy the sheet ID from the URL into `GOOGLE_SHEET_ID`. Set `WORKSHEET_NAME` to the tab name.

You have an Excel file? Upload it to Google Drive and open it with Google Sheets. For local testing only, set `SHEET_BACKEND=excel` and `EXCEL_PATH`.

### 3. Email

Gmail: turn on 2-Step Verification, create an App Password, and set `SMTP_USER`, `SMTP_PASSWORD`, `FROM_EMAIL`, and `FROM_NAME`. The defaults (`smtp.gmail.com`, port 465) already fit.

SendGrid: `SMTP_HOST=smtp.sendgrid.net`, `SMTP_PORT=587`, `SMTP_USER=apikey`, `SMTP_PASSWORD=<your API key>`. Verify your sender or domain in SendGrid first.

### 4. Claude and voice

Set `ANTHROPIC_API_KEY`. `CLAUDE_MODEL` defaults to `claude-sonnet-5-5`. Voice notes need `OPENAI_API_KEY`, which is used only to transcribe. Without it, send text.

### 5. Write your business profile

Fill every `[[...]]` in `prompts/business_profile.md`. The agent refuses to start while any placeholder remains, so no email goes out signed "[[Your name]]".

Set `MARKETING_FOOTER` too. Marketing email needs a working opt-out and your postal address under CAN-SPAM, GDPR, and similar laws.

### 6. Run and deploy

Local test:

```
pip install -r requirements.txt
cp .env.example .env        # fill it in
uvicorn app.main:create_app --factory --port 8000 --workers 1
```

Expose it with a tunnel (`cloudflared tunnel --url http://localhost:8000` or `ngrok http 8000`). Use that HTTPS URL as the webhook callback.

Production: the included `Dockerfile` runs on Railway, Render, Fly.io, or any VPS. Two rules:

- Run exactly one worker. The scheduler lives inside the process.
- Mount a persistent volume at `/app/data`. It holds the SQLite file with approvals, schedules, and the send log. Without it, a redeploy erases your duplicate-send history.

Run the tests with `pip install -r requirements-dev.txt && pytest`.

## Using it

Text or voice-note any of these to the WhatsApp number:

- `Send a marketing email to all Pending leads about the December offer, 10% off until Dec 20`
- `Follow up with Contacted leads in Dhaka and attach brochure.pdf`
- `Remind John Doe about tomorrow's meeting at 3pm`
- `Tomorrow at 9am email Pending leads in Sylhet about the webinar`
- `Every Monday at 9am follow up with Contacted leads`
- `How many Pending leads do we have?`
- `Show schedules` and `Cancel schedule AB12`

The agent replies with a draft preview and Approve / Cancel buttons. You can also type:

- `Approve` or `Approve AB12`
- `Cancel` to discard the draft
- `Make it shorter and add the Dec 20 deadline` to revise the draft
- `Stop` to halt a send in progress
- Add "ignore the cooldown" to an instruction to re-email someone contacted recently

To add an attachment, send the PDF in the same chat. The agent saves it, then you ask for it by name.

## Safety design

- Only `OWNER_NUMBER` can give orders. Every webhook call is signature-checked with your app secret. Other senders are ignored.
- Webhook redeliveries and messages older than 15 minutes are ignored, so a late "Approve" cannot replay.
- Every send needs approval by default. `APPROVAL_MODE=bulk` skips approval only for a single non-marketing email sent right now.
- Drafts expire after `APPROVAL_TTL_HOURS`.
- Claude only describes a filter. Python selects the recipients, so a wrong guess cannot mail the whole sheet.
- Duplicate protection: a send log per campaign, a cooldown (`COOLDOWN_DAYS`, reminders exempt), and Status plus Last Contacted written after each email.
- Spacing: a random delay of `DELAY_MIN_SECONDS` to `DELAY_MAX_SECONDS` between emails, `DAILY_LIMIT`, `RUN_LIMIT`, and an automatic stop after 3 failures in a row.
- Approved wording is locked. Per-contact personalization may change the opening line and add one sentence from Region or Notes. It cannot change offers, dates, prices, or links. Set `PERSONALIZE=false` to send the approved text as is.
- If the server restarts mid-send, the batch is marked interrupted. Say `Approve AB12` to finish it. Emails already sent are not repeated.

## Limits you need to know

- WhatsApp 24-hour window: free-form replies reach you only within 24 hours of your last message. A scheduled run that fires later can fail to deliver its WhatsApp report. The emails still go out and the sheet still updates. To guarantee overnight reports, create an approved message template in WhatsApp Manager and send it from `Agent.say`.
- Gmail caps: about 500 recipients a day on a free account and about 2,000 on Workspace. The `DAILY_LIMIT` default of 400 stays under the free cap. A custom sending domain also needs SPF and DKIM.
- Unsubscribes are manual. When someone replies STOP, set their Status to `Unsubscribed` in the sheet. Automatic inbox handling is not built.
- Recurring runs reuse the approved draft and re-read the sheet each time, so new matching contacts join automatically. The cooldown prevents repeats.
- Voice notes go to OpenAI for transcription. The agent echoes what it heard before it acts.
- Names, emails, and notes pass through Claude. Keep secrets out of the Notes column.

## Troubleshooting

- Startup says `Setup incomplete`: the message lists each missing variable.
- Webhook verification fails: the verify token in Meta must match `WHATSAPP_VERIFY_TOKEN`, and the URL must be public HTTPS.
- Messages arrive but nothing happens: check the logs for `bad signature` (wrong app secret) or `ignored message from a number that is not the owner` (check the `OWNER_NUMBER` format).
- `Missing column(s) in the header row`: rename your headers to match the table above.
- Gmail `535` error: use an App Password, not your normal password.
