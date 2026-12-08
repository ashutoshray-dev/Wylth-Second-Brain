# AIS-OS Intake

This is the source-of-truth file for your AIOS. Fill it in by typing, voice-pasting (Wispr Flow / OS dictation), or running `/onboard` for a guided conversation. Whichever mode, this file is what `/onboard` reads to scaffold your Day-1 setup.

**Hard cap: 7 questions.** Each answerable in under 60 seconds. Don't overthink — you can edit and re-run `/onboard` any time.

---

## Q1 — Who are you, what do you sell, who do you sell it to?

Identity, offer, ICP. One paragraph each is fine.

```
Identity: Wylth is an independent, mutual fund-first WealthTech platform built exclusively for Mutual Fund Distributors (MFDs). Our mission is to empower financial distributors with technology that simplifies their business operations, strengthens client relationships, and helps them build scalable, independent wealth management businesses. We provide technology infrastructure rather than operating our own mutual fund distribution or financial advisory business.

Offer: We offer a mutual fund-first, multi-asset wealth management platform designed for Mutual Fund Distributors (MFDs). Our platform brings together mutual fund transactions, investor and lead management, business operations, portfolio analytics and reporting, client engagement, and AI-driven communication and campaigns in one unified ecosystem. It also supports multi-asset offerings, including mutual funds, bank and corporate deposits, bonds, pre-IPO securities, insurance and loans. Additionally, we provide white-label websites, customer portals and mobile applications that allow distributors to serve investors under their own brand.

ICP: Our primary target customers are Mutual Fund Distributors (MFDs), particularly mid-sized to large distribution businesses looking to scale their operations, expand their financial product offerings and strengthen client relationships. We also serve Independent Financial Advisors (IFAs) and Registered Investment Advisers (RIAs), providing them with technology for investor management, mutual fund transactions, portfolio reporting, research and client engagement. Our platform is designed for financial professionals who want to grow their wealth management businesses using integrated technology while retaining ownership of their clients and operating under their own brand.
```

---

## Q2 — Paste 1-2 things you've written recently. Don't edit them.

An email, a LinkedIn post, a DM, a doc — anything that sounds like you when you're not trying. **Paste verbatim.** Do not type these mid-conversation with Claude — chat-shaped samples are worse than no samples (voice contamination).

```
Sample 1 — LinkedIn post
Run your MFD business from one screen. 🎬

Wylth CRM + Mobile App brings everything a Mutual Fund Distributor runs on into one platform:

✅ Lead Management
✅ Client 360
✅ Client Engage
✅ Relationship Manager view
✅ Scheduled reports
📱 Mobile App: your office, in your pocket

Leads to reports. One platform.

👉 Book a demo: https://www.wylth.com

Screens show demo data, for illustration.

#MutualFundDistributor #MFD #CRM #WealthTech #Wylth

[CRM for mutual fund distributors, MFD software India, lead management for financial advisors, client 360 view, mobile app for MFDs, Wylth CRM]
url(for reference): https://lnkd.in/p/dKQxcFU3

Sample 2 — LinkedIn post
3 hours on a client pitch deck? Try 3 minutes. 🃏

Wylth AI builds a personalised pitch deck for your client in 3 simple steps:

1️⃣ Open Wylth AI from the Marketing menu and add client details, CAS and goals
2️⃣ AI drafts a personalised strategy, and you can edit every point
3️⃣ Review the summary and hit Generate: your deck is ready in seconds

Nothing is created without your sign-off.

👉 Book a demo: https://www.wylth.com

Screens show demo data, for illustration.

#MutualFundDistributor #MFD #AI #WealthTech #Wylth

[AI pitch deck for financial advisors, client presentation for MFDs, personalised investment proposal, AI tools for mutual fund distributors, Wylth AI]
url(for reference): https://lnkd.in/p/d_JsCANG
```

---

## Q3 — What are your 2-3 biggest priorities for the next 90 days?

Quarterly priorities. Not yearly aspirations. Things that, if not done by July, would make you say "I wasted Q2."

```
1. Implementing AI-driven workflow automation across internal teams

Identify high-impact, repetitive workflows across Sales, Customer Success, Marketing and Operations, and build, deploy and measure AI-powered solutions that reduce manual effort, save employee hours and improve operational efficiency. The goal is to deliver measurable business outcomes rather than just build AI prototypes.

2. Enhancing the wealth management platform and its capabilities

Continue strengthening Wylth's unified wealth management platform by improving its operational capabilities, multi-asset offerings, CRM and investor experience, making it easier for financial distributors to manage and scale their businesses.

3. Expanding platform adoption among financial distributors

Increase adoption among Mutual Fund Distributors (MFDs), IFAs and other financial professionals by demonstrating the value of Wylth's integrated technology, white-label solutions and multi-asset capabilities.
```

---

## Q4 — Where does revenue actually land, and where is it tracked?

Multiple answers OK. Stripe? Skool? GoHighLevel? QuickBooks? A spreadsheet?

```
Revenue primarily comes from subscription fees paid by Mutual Fund Distributors and is received by A3 Tech (India) Pvt. Ltd., the company operating Wylth. Payments are made through UPI or bank transfers. Wylth's website also describes a payment verification process involving transaction references and confirmation by its team. However, I couldn't find publicly available information specifying which internal accounting or revenue-tracking system the company uses.
```

---

## Q5 — Where do you talk to customers, your team, and the outside world day-to-day?

Email (which one — Gmail / Outlook)? Slack? Teams? DMs (Skool / Discord / iMessage)? Phone?

```
Primary communication channels used:
- Email: Gmail (primary), with some customer communications via the platform's built-in messaging
- LinkedIn: Primary outbound and community engagement platform for prospecting and networking
- Phone: Direct client calls via Zoom/Google Meet
- Internal team communication: Primarily via Slack channels for real-time collaboration
- Calendar: Google Calendar (inferred from Gmail) for scheduling all meetings and calls
```

---

## Q6 — Where do meeting recordings, notes, and important docs live?

Granola? Otter? Fireflies? Google Drive? Notion? Dropbox? A folder on your desktop you keep meaning to organize?

```
Meeting recordings and notes: Primarily stored in Google Drive (shared company folder), with some recordings from Zoom calls automatically saved to Google Drive via integration. Product documentation and internal knowledge base: Notion workspace (wylth-product). Financial documents and regulatory materials: Secure Google Drive folder with restricted access. Customer communications and transcripts: Saved in Gmail labels and forwarded to Google Drive archive.
```

---

## Q7 — What's the one task that eats your week, and where do you currently track work?

The single biggest time-suck or recurring drudgery. Plus where tasks/projects live (ClickUp / Asana / Linear / Notion / a notebook).

```
Note: While public information shows Wylth has AI-automated partner onboarding and CRM setup, the single biggest time-suck appears to be sales call analysis and customer support follow-up across multiple client communications.

Work tracking: For a fintech company of this scale, typical tools would be ClickUp or Asana for project management, with specialized tools like Notion or Confluence for documentation, and potentially Linear for engineering/tech operations.
```

---

When this file is filled, run `/onboard` (or re-run it) and the wizard will scaffold your Day-1 file set: `context/`, `references/voice.md`, populated `connections.md`, and a filled `CLAUDE.md`.
