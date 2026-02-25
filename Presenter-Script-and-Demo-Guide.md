# Working Smarter with Claude
## Presenter Script & Demo Guide

**Duration:** 45 minutes (20 min slides, 20 min demos, 5 min Q&A)
**Presenter:** Gregg
**Audience:** Mixed technical ability — business professionals to developers

---

## Pre-Session Checklist

- [ ] Claude Pro account logged in on browser (claude.ai)
- [ ] Claude Desktop App installed with Cowork enabled
- [ ] "Riverside Cafe" Project pre-created in Claude with all 4 sample docs uploaded
- [ ] Terminal open with Claude Code installed (for dev demo)
- [ ] Phone ready with 1-833-CLAUDE-0 saved — test speakerphone setup
- [ ] Wi-Fi confirmed working
- [ ] Presentation loaded and displaying properly
- [ ] Sample demo documents in a folder (provided with this deck)

---

## Slide-by-Slide Script

### SLIDE 1 — Title (0:00 - 2:00)

Welcome everyone! Today we're going to explore Claude — Anthropic's AI assistant — and how it can help anyone in this room work smarter, regardless of your technical background.

We'll see real demos, walk through practical use cases, and by the end you'll know exactly which tool to reach for and when.

---

### SLIDE 2 — Agenda (2:00 - 3:00)

Quick overview of what we'll cover. The biggest chunk — about 20 minutes — is the Claude Code deep dive with live demos. We'll keep it interactive, so shout out questions as we go.

---

### SLIDE 3 — Section: What is Claude?

*Transition slide — brief pause*

---

### SLIDE 4 — About Anthropic (3:00 - 5:00)

Anthropic was founded in 2021 by former members of OpenAI, including siblings Dario and Daniela Amodei.

Their core philosophy is building AI that's safe and beneficial. They pioneered "Constitutional AI" — which means Claude is trained to be helpful, harmless, and honest.

They're one of the three major AI companies alongside OpenAI (ChatGPT) and Google DeepMind (Gemini).

---

### SLIDE 5 — Ways to Access Claude (5:00 - 7:00)

Claude is everywhere. Let me walk through all the ways you can use it:

**Primary:**
- **Browser** — Go to claude.ai, sign up, start chatting. Zero friction.
- **Desktop App** — Mac and Windows. This unlocks "Cowork" mode which we'll see shortly.
- **Mobile** — iOS and Android. Great for quick questions, voice input, snapping photos of things.
- **Terminal** — Claude Code for developers. We'll deep dive on this.

**And here's where it gets interesting:**
- **Slack** — Claude can live in your Slack workspace. Team members chat with it in channels.
- **Telegram** — There's an official Claude bot.
- **Phone** — Yes, you can CALL Claude! We'll actually do this live at the end.

---

### SLIDE 6 — What Makes Claude Different (7:00 - 9:00)

Four key things set Claude apart:

1. **Nuanced Understanding** — It handles complex, multi-step instructions really well.
2. **Honest & Transparent** — It tells you when it doesn't know. No confident hallucinations.
3. **Thoughtful Outputs** — The quality of writing and reasoning is noticeably high.
4. **Long Context** — Can handle ~200K tokens. That's roughly a full novel.

---

### SLIDE 7 — Plans & Pricing (9:00 - 11:00)

- **Free** — Great to try out. Limited daily messages.
- **Pro ($20/mo)** — Where most people land. All models, Claude Code, Projects.
- **Max ($100-$200/mo)** — For power users. 5x or 20x Pro usage.
- **Team ($25/seat/mo)** — For businesses. Shared projects, admin console.
- **Enterprise** — Custom pricing for larger orgs.

**Key point:** Start free, upgrade when you hit limits. Most people find Pro is the sweet spot.

---

### SLIDE 8 — Model Options (11:00 - 13:00)

Think of it like choosing a car:
- **Haiku** = compact car. Fast, efficient, cheap. Great for quick tasks.
- **Sonnet** = reliable sedan. Best balance. This is what most people use.
- **Opus** = luxury vehicle. Most powerful, slower, more expensive. For complex work.

---

### SLIDE 9 — Anthropic's Values (13:00 - 14:00)

The "Helpful, Harmless, Honest" framework. Not just marketing — it's genuinely baked into how Claude behaves. You'll notice it's useful without being reckless, and honest about its limitations.

---

### SLIDE 10 — Section: Three Ways to Use Claude

*Transition — we're moving into the demo section*

---

### SLIDE 11 — Claude Chat (14:00 - 17:00)

**SLIDES (1 min) then LIVE DEMO (2 min)**

Chat is the most familiar interface. Show claude.ai in the browser.

**Demo suggestions:**
- "Help me write a professional email declining a meeting invitation politely"
- Show how you can iterate: "Make it a bit more casual" / "Add a suggestion for an alternative time"
- Upload a document and ask Claude to summarise it

**Key point:** Zero learning curve. This is where everyone should start.

---

### SLIDE 12 — Claude Projects (17:00 - 19:00)

**SLIDES (1 min) then transition to demo on next slide**

Projects are persistent workspaces. Upload docs, set custom instructions, and Claude remembers everything.

---

### SLIDE 13 — Demo: Sample Project Setup (19:00 - 23:00)

**LIVE DEMO (4 min)**

This is the "Riverside Cafe" demo. Walk through:

1. **Create Project** — Click New Project, name it "Riverside Cafe"
2. **Set Instructions** — "You are a marketing and operations assistant for Riverside Cafe, a family-run coffee shop. Write in a warm, friendly tone. Our target audience is local professionals and families."
3. **Upload Docs** — Add the 4 sample documents provided
4. **Try Prompts:**
   - "Write 3 Instagram posts for our new spring menu" — point out how it references actual menu items
   - "Draft a response to a customer complaining about slow weekend service" — show brand-aware tone
   - "Suggest 5 ways to increase weekday footfall based on our customer feedback" — show it uses the feedback doc

**Key point:** Without the project context, you get generic answers. WITH it, Claude knows your menu, your voice, your customers.

---

### SLIDE 14 — Claude Cowork (23:00 - 25:00)

**SLIDES (1 min) then LIVE DEMO (1 min)**

Cowork is the step up from Chat. It runs in the desktop app and can actually CREATE things.

**Quick Demo:**
- Ask Cowork to "Create a one-page weekly staff rota template for Riverside Cafe"
- Show how it creates an actual file you can download

---

### SLIDE 15 — Section: Claude Code Deep Dive

*Transition to the main event*

---

### SLIDE 16 — What is Claude Code? (25:00 - 27:00)

Claude Code is an agentic tool — it understands your code, makes changes, and verifies results. Like having a capable developer on tap.

---

### SLIDE 17 — Where to Use Claude Code (27:00 - 30:00)

Walk through the five environments. For non-developers, emphasise that this is increasingly accessible through VS Code and IDE integrations.

**Demo (3 min):**
- Open terminal, run `claude`
- Show a simple interaction — "What does this project do?" or "Find all TODO comments"
- Show it making a change and running tests

---

### SLIDE 18 — Integrations (30:00 - 33:00)

Email, Calendar, Slack integrations via MCP.

**If possible, quick demo:**
- Show Claude summarising Slack messages
- Or show it pulling calendar context for meeting prep

---

### SLIDE 19 — The Ecosystem (33:00 - 35:00)

**Plugins** = WHAT Claude can do (add capabilities)
**Skills** = HOW it does things (specialised instructions)
**Agents** = Work AUTONOMOUSLY (multi-step tasks)
**Teams** = SCALE across organisations

---

### SLIDE 20 — Section: Business Use Cases

*Brief transition*

---

### SLIDE 21 — Claude in Your Business (35:00 - 37:00)

Six areas where Claude makes immediate impact. Highlight 2-3 that are most relevant to your audience:

- Content & Marketing
- Data & Analysis
- Operations
- Sales & Support
- Legal & Compliance
- Product & Strategy

---

### SLIDE 22 — A Day with Claude (37:00 - 38:00)

Paint the picture of end-to-end daily use. Each task takes minutes instead of hours.

---

### SLIDE 23 — Getting Started (38:00 - 39:00)

Three steps:
1. Try claude.ai (free)
2. Download the desktop app
3. Explore Claude Code

---

### SLIDE 24 — Let's Call Claude! (39:00 - 42:00)

**THE WOW MOMENT**

"We've seen Claude in a browser, on desktop, in the terminal, and in Slack. But here's something most people don't know..."

Put phone on speaker. Call **1-833-CLAUDE-0** (1-833-252-8330).

- Ask the audience for a question
- Good fallback: "Give me 3 tips for marketing a local cafe"
- Keep to 1-2 questions

*"As you can see, Claude really is everywhere."*

---

### SLIDE 25 — Thank You / Q&A (42:00 - 45:00)

Open the floor for questions.

**Common Q&A prep:**
- "Is it safe for business data?" → Anthropic doesn't train on your inputs. Enterprise adds extra controls.
- "How does it compare to ChatGPT?" → Similar capabilities, Claude is strong on nuanced instructions and longer tasks.
- "Is there a free version?" → Yes, claude.ai has a free tier.
- "What about privacy?" → Strong privacy policies. Enterprise offers additional controls.
- "Can I use it offline?" → No, requires internet.

---

## Demo Documents Included

The following sample documents are provided in the "Demo Sample Documents" folder:

1. **01-Brand-Guide.md** — Riverside Cafe brand identity, tone of voice, visual guidelines
2. **02-Menu-and-Pricing.md** — Full menu with prices, including new Spring Menu
3. **03-Customer-Feedback-Summary.md** — Review analysis, common themes, suggestions
4. **04-Recent-Social-Media-Posts.md** — Last 2 weeks of Instagram posts with engagement data

Upload all 4 to your Claude Project before the presentation for the live demo.

---

## Tips for a Great Presentation

- **Test everything beforehand** — Wi-Fi, demos, phone call, all logins
- **Have the Project pre-built** — Don't waste demo time uploading documents
- **Keep demos punchy** — Show the result, explain why it's impressive, move on
- **Relate to the audience** — "Imagine doing this for YOUR business"
- **The phone call is the closer** — Save it for the end, it always gets a reaction
- **Be honest about limitations** — Claude isn't perfect, and acknowledging that builds trust
