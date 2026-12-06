# Flocci Chat

**Turn product knowledge into powerful customer support.**

Embeddable AI support trained on your site, rendered single-page app pages, and uploaded files, with HMAC-verified customer identity, live screen context, custom API actions, and real-time human takeover.

- **Live App:** [https://chat.flocci.in](https://chat.flocci.in)
- **Customer Guide & Docs:** [https://heyafsar.github.io/flocci-chat-showcase/](https://heyafsar.github.io/flocci-chat-showcase/)
- **Flocci Ecosystem:** [https://flocci.in](https://flocci.in)
- **Plans & Free Credits:** [https://account.flocci.in/plans](https://account.flocci.in/plans) (Free to start: 500 free credits on workspace creation + Founders Gift; 1 credit per AI reply; 0 credits during human takeover)

![Cover](cover.png)

---

## A Day Inside Flocci Chat

### Before Flocci Chat: Blind Crawlers, Generic FAQs, Per-Seat Bloat

At 9:30 AM, a logged-in customer hits a billing issue inside your React web app and opens your support widget. Your old chatbot only crawled your public marketing sitemap, so it knows nothing about your logged-in screens. It has no idea who the customer is, cannot check their subscription status, and responds with a generic link to your homepage. Frustrated, the customer asks for a human, only to wait in an email queue because the widget cannot stream live operator replies. Meanwhile, your finance team is paying Intercom or Zendesk per-seat fees plus per-resolution AI surcharges.

### After Flocci Chat: Passive SPA Learning, Verified Identity, Live Handoff

At 9:30 AM, that same customer opens **Flocci Chat** (`https://chat.flocci.in/widget.js`). Because Flocci Chat uses **passive DOM ingestion**, it already learned from the rendered pages of your single-page app. Because your app called `flocciChat.identify(user, hmac)` and `flocciChat.setContext(...)`, the assistant knows exactly who is asking and which screen they are looking at.

It runs a custom **API action** against your backend, checks their live subscription state, and gives a grounded answer in seconds. When a complex billing edge case needs human judgment, Chat escalates to a ticket, alerts your team, and switches seamlessly into **live human takeover**. Your operator replies from the dashboard inbox or a shareable email link, messages stream both ways in real time, the bot stays quiet, and your team pays **0 AI credits** while a human is handling the thread.

---

## Exhaustive Functional Guide

### 1. Three-Way Knowledge Ingestion

1. **Operator Crawl:** Point Flocci Chat at your sitemap, `robots.txt`, `llms.txt`, or documentation URLs.
2. **Passive Rendered-DOM Ingestion:** Standard crawlers miss client-rendered single-page applications. As visitors browse your app, the Flocci Chat widget submits the fully-rendered DOM of visited pages so your knowledge base stays complete automatically.
3. **Manual File Uploads:** Upload internal guides, PDFs, and policy documents directly in the operator dashboard.

### 2. Hybrid Retrieval & Answer Policy Engine

- **Hybrid Semantic + Lexical Search:** Combines vector similarity and full-text lexical matching with reranking. Paraphrased questions (such as *"when do I get my money back?"*) accurately surface your refund policy even when exact keywords differ.
- **Answer Policy Engine:** Configure assistant persona, confidence thresholds, and clarifying follow-up behavior. When docs do not cover a question, Chat gives an honest grounded fallback instead of inventing an answer.
- **Live Web Search (Optional):** When enabled for a workspace, Chat can search the live web and cite sources for time-sensitive questions beyond your static docs.

### 3. Identity Handshake, Live Context & Custom Actions

- **HMAC-Verified Identity (`flocciChat.identify(user, hmac)`):** Cryptographic HMAC-SHA256 verification ensures the assistant knows the true identity of signed-in customers without trusting spoofable client fields.
- **Live Screen Context (`flocciChat.setContext(...)`):** Pass live application state alongside each message inside an isolated context frame so answers match what the user sees on screen right now.
- **Agentic Custom Actions:** Use built-in ticket tools (`create_support_ticket`, `get_my_support_tickets`) or configure custom API actions in your dashboard to check orders, inspect subscriptions, or trigger workflows with verified end-user headers.

### 4. Real-Time Human Takeover & Two-Way Streaming

- **Instant Bot Pause:** The moment an operator replies in the dashboard inbox or via an emailed share link (or flips the takeover toggle), the AI bot steps back automatically.
- **Live Two-Way Streaming:** Visitor messages and operator replies stream in real time with unread badges, tab-title notifications, and automatic reconnect catch-up.
- **Zero Credits in Human Mode:** Visitor and operator messages during human takeover cost 0 AI credits.
- **Privacy & Hand-Back:** Operator email addresses are never exposed to visitors. When a ticket is resolved or closed, or when the operator toggles hand-back, the assistant resumes cleanly.

### 5. Observability, Permissions & Quality Insights

- **SLO & Reliability Dashboard:** Track retrieval hit rates, confidence distributions, escalation triggers, and unanswered question observations.
- **One Canonical Widget Script:** Embed one lightweight script (`https://chat.flocci.in/widget.js`) with no per-site manual redeploys needed when updates ship.
- **Two-Plane Access:** Sign in to the operator dashboard with Flocci Account (Google SSO or workspace login) with per-app or ecosystem-wide sign-out.

---

## Flocci Ecosystem Perspective

### Sibling Products Powering the Experience
- **Flocci Official Website (`flocci.in`):** Runs Flocci Chat directly on the public marketing site to answer visitor questions across 20+ products.
- **Flocci Recall:** Pairs Flocci Chat's live web search with Recall's `search_my_saved_content` custom action so users can query their own saved knowledge.
- **Flocci Account (`account.flocci.in`):** Provides unified Google SSO and workspace credit billing.

### Flocci Graph & Flocci Graph Search
Flocci Chat is both a **Graph emitter** and the **Graph's primary consumer**:
- **Events Emitted:** `chat.message.answered` (mode, confidence, retrieval hits, actions executed), `chat.handoff.created` (ticket ID and escalation triggers), `chat.action.executed`, and `chat.takeover.changed`. Zero raw message text enters Flocci Graph.
- **Cross-App Grounding (`my_flocci_activity`):** For authorized Flocci workspaces, Chat reads Flocci Graph to answer questions about a signed-in user's own cross-app activity (apps used, recent actions, credit spend) and lets tenant admins ask Chat about support performance: *"How often is our support bot falling back instead of answering?"* or *"How many conversations escalated to a human this month, and why?"*

### Flocci Intelligence
- Powers streamed answers, multi-step tool calling, semantic embeddings for hybrid retrieval, and automated response quality evaluation out of the box with zero external API keys to configure.

### Unified Flocci Account & Plans
- Free to start at [https://account.flocci.in/plans](https://account.flocci.in/plans) with **500 free credits on workspace creation** (plus Founders Gift).
- Metered at **1 credit per answered AI message**, with **0 credits charged** during human takeover.

---

## Competitor Comparison

| Capability | Flocci Chat | Intercom (Fin AI + Inbox) | Zendesk AI | Chatbase / Generic Widgets |
| :--- | :--- | :--- | :--- | :--- |
| **SPA Coverage** | Passive rendered-DOM capture + crawl + uploads | Public help-center crawl | Help-center articles | Sitemap crawl + uploads |
| **Customer Identity** | HMAC-SHA256 verified `identify()` + live `setContext()` | Identity verification (paid tiers) | JWT/SSO (enterprise tiers) | Usually anonymous |
| **Custom API Actions** | Built-in ticket tools + custom dashboard API actions | Custom Actions (add-on) | Sunshine / Integrations | Limited webhooks |
| **Human Takeover** | Live two-way streaming + email share link; 0 AI credits | Per-seat inbox + per-resolution fee | Per-agent seat + AI add-on | Often no built-in live inbox |
| **Pricing Model** | 1 credit per AI reply; 0 credits in human mode; 500 free credits | High per-seat + $0.99/resolution | High per-agent + AI tier | Monthly message-bucket tiers |

---

## Showcase

![Showcase](hero.png)

---

## Get Started

- Launch Flocci Chat: [https://chat.flocci.in](https://chat.flocci.in)
- View Plans & Free Credits: [https://account.flocci.in/plans](https://account.flocci.in/plans)
- Read the Live Docs: [https://heyafsar.github.io/flocci-chat-showcase/](https://heyafsar.github.io/flocci-chat-showcase/)
- Explore the Ecosystem: [https://flocci.in](https://flocci.in)
