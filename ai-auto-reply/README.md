# Boostnix AI Reply — AI auto-reply for Facebook Messenger & WhatsApp

**Designed & developed by Abid Islam** (Boostnix Media) · built December 2026 · runs at ai.boostnixmedia.com

> This page only shows **what the system does and how it works**. The source code is private and is not published here.

## What it does
A customer messages a business page on Facebook Messenger or WhatsApp. Within seconds an AI replies like a real staff member: in Bangla or English, short and friendly, with the right product photo, price and link. When the customer wants to buy, it collects the order and sends it straight to the shop's admin panel.

## How it works
```mermaid
flowchart LR
    A[Customer sends a message<br/>Messenger / WhatsApp] --> B[Meta sends it to<br/>Boostnix AI Reply]
    B --> C{Which business?}
    C --> D[AI reads that business's<br/>own products, prices, rules]
    D --> E[Human-like reply<br/>+ photo + link]
    E --> A
    D --> F[Customer wants to buy]
    F --> G[Order saved in the<br/>shop's admin panel]
    H[Shop owner replies himself] -.->|AI pauses for that chat| D
```

1. **One panel, many businesses.** Like a hosting panel: a list of all client pages, each with its own Messenger page, WhatsApp number, product list, chats and orders. "+ New client" adds another business in a minute.
2. **Learns only from the business itself.** The AI answers only from that business's own product / service list and rules, so it never invents prices or products.
3. **Asks what the customer wants**, then shows matching items with photos and links.
4. **Takes orders.** Name, phone, address and item are collected in chat and saved as a new order (for Boostnix Media it goes straight into the website's admin, marked "AI chat").
5. **Human takeover.** If the owner replies by hand, the AI stays quiet in that chat.
6. **On / off switch** per business, a **test chat** to try it before going live, and a log of every conversation.

## Screens
| All businesses | Products & services the AI uses |
|---|---|
| <img src="screenshots/all-businesses.jpg" width="420"> | <img src="screenshots/products-services.jpg" width="420"> |

## Highlights
- Facebook Messenger + WhatsApp Cloud API
- Google Gemini AI, Bangla + English
- Multi-client: one system for ~20 business pages
- Orders, chats and products managed from one simple Bangla admin panel
- Runs on normal cPanel hosting (no special server)

---
## বাংলা
কেউ ফেসবুক পেজ বা হোয়াটসঅ্যাপে মেসেজ দিলে AI নিজে থেকে মানুষের মতো উত্তর দেয়, ছবি-দাম-লিংক পাঠায়, আর অর্ডার নিয়ে সরাসরি অ্যাডমিন প্যানেলে পাঠিয়ে দেয়। এক প্যানেল থেকে অনেক ক্লায়েন্টের পেজ চালানো যায়। এখানে শুধু কীভাবে কাজ করে সেটা দেখানো হয়েছে, ভেতরের কোড দেখানো হয়নি।

ডিজাইন ও ডেভেলপ করেছেন **আবিদ ইসলাম**।
