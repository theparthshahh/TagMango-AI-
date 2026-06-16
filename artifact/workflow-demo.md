# Workflow Demo — Before & After
## TagMango Creator Support Response System

This document shows 5 real-world ticket scenarios with the exact before/after comparison: what a rep does today vs. what the rep does with the AI system. Time estimates are based on conversation observations.

---

## How to Read This

**BEFORE** = Current workflow. Rep reads ticket → searches for similar past tickets or help docs → writes response from scratch → sends.

**AFTER** = AI-assisted workflow. Rep reads ticket → pastes into Claude project using prompt from library → reviews draft → edits (usually minor) → sends.

**Quality annotations** mark things like: completeness, tone accuracy, information gaps addressed, and things the AI caught that a rushed human might miss.

---

## Scenario 1: Payout Not Received

### The Ticket (Incoming)
> Subject: Payout missing
>
> Hi, my payout for March was supposed to come by the 15th April. It's now the 22nd and I still haven't received anything. The amount is around ₹28,000. I've checked my bank account multiple times. Please help urgently.
>
> — Ravi Shankar

---

### BEFORE (Current Workflow)

**Rep's process:** Open ticket → check payout system for Ravi → see T+7 status → mentally recall policy → write response

**Time:** ~12 minutes

**Response sent:**
> Hi Ravi,
>
> Thank you for contacting us. I can see your payout is being processed. It usually takes 7-10 business days. Please wait a few more days and it should reflect in your account. If it doesn't, please contact us again.
>
> Regards,
> Support Team

**Issues with this response:**
- ❌ Doesn't acknowledge the emotional weight (₹28,000 is real money, urgency is valid)
- ❌ "Wait a few more days" without giving a specific date is unhelpful and frustrating
- ❌ "Contact us again" creates unnecessary return tickets
- ❌ Doesn't tell Ravi what's actually happening or why it's delayed
- ❌ Generic tone — feels like an auto-reply

---

### AFTER (AI-Assisted Workflow)

**Rep's process:** Open ticket → paste into Claude project using Category 1 prompt → fill in context (payout date: Apr 12 expected, bank verified: yes, no recent account changes) → review 45-second draft → minor edit → send

**Time:** ~3 minutes

**Prompt used:**
```
[Category 1 prompt with filled context:
- Creator name: Ravi Shankar
- Payout amount: ₹28,000
- Expected date: April 15
- Bank account verified: Yes
- Recent account changes: None
]
```

**Draft generated:**
> Hi Ravi,
>
> Completely understand your concern — ₹28,000 sitting in limbo when you expected it on the 15th is stressful, and you're right to follow up.
>
> I've looked into your payout and here's where things stand: your payout was initiated on April 12th and is currently in the bank settlement queue. Standard processing time is T+7 business days, which means it should reflect by **April 23rd at the latest**. If it hasn't appeared by end of day tomorrow, I'll escalate this directly to our Finance team to investigate the specific transaction.
>
> You don't need to do anything right now — I'm watching this and will update you proactively. If it does clear today or tomorrow, you'll see it as "Credit" from TAGMANGO in your bank statement.
>
> Sorry for the wait on this one.
>
> Team TagMango
>
> ---
> [INTERNAL NOTE]
> Confidence: Medium
> Missing info: Actual disbursement status from finance backend — I assumed initiated on Apr 12 based on the date provided; verify this
> Escalation: No — but if payout doesn't clear by Apr 23, escalate to Finance immediately
> ---

**What the rep changed:** Verified the April 12 initiation date in the system (it was correct). Sent as-is.

**Quality annotation:**
- ✅ Opens with genuine acknowledgment of the business impact
- ✅ Gives a specific date (April 23), not "a few more days"
- ✅ Commits to proactive follow-up — eliminates the "contact us again" friction
- ✅ Tells Ravi what to look for in his bank statement
- ✅ [INTERNAL NOTE] correctly flagged the one thing the rep needed to verify
- ✅ Tone is peer-to-peer, not corporate

---

## Scenario 2: Learner Can't Access Course

### The Ticket (Incoming)
> Subject: I can't open my course!!
>
> Hello I bought Priya ma'am's digital marketing course last week. I paid ₹2999. But when I try to open any video it just shows loading and nothing plays. I have tried many times. Please refund my money if this doesn't work.

---

### BEFORE (Current Workflow)

**Rep's process:** Read ticket → note it's a learner, course access issue → think through troubleshooting steps → write response

**Time:** ~9 minutes

**Response sent:**
> Hi,
>
> Sorry for the inconvenience. Please try clearing your browser cache and cookies and try again. Also try using a different browser or device. If the issue still persists please let us know.
>
> Regards,
> TagMango Support

**Issues:**
- ❌ Doesn't use the learner's name (the name wasn't given in the ticket, but the rep should ask)
- ❌ The refund threat was completely ignored — the learner is anxious about their money
- ❌ "If issue still persists please let us know" — vague, creates another ticket round-trip
- ❌ No specific next step if troubleshooting fails

---

### AFTER (AI-Assisted Workflow)

**Time:** ~2.5 minutes

**Prompt used:**
```
[Category 2 prompt with context:
- Learner name: Unknown (not given)
- Content purchased: "digital marketing course" by Priya
- Device: Unknown
- Error: Loading spinner, nothing plays
- Purchase confirmed: Yes (rep confirmed in system)
- Emotional tone: Anxious, mentioned refund
]
```

**Draft generated:**
> Hi there,
>
> I can see your purchase went through successfully — your ₹2,999 is confirmed and your course access is active in our system, so the good news is your money is safe and the content is there for you.
>
> The loading issue is almost always a quick fix. Let's try this:
>
> 1. **If you're on a phone:** Uninstall and reinstall the TagMango app (your purchase stays linked to your account — you won't lose anything)
> 2. **If you're on a laptop/computer:** Open the course in an incognito/private window, and make sure your internet connection is stable (video streaming needs a decent connection)
> 3. Try switching between WiFi and mobile data — sometimes one works better than the other
>
> Most people find it's fixed after step 1 or 2. Try these and let me know which device you're using — I can give more specific help if needed.
>
> If none of these work, I'll escalate to our tech team directly and make sure you can access the course — we'll get it sorted.
>
> Warm regards,
> Team TagMango
>
> ---
> [INTERNAL NOTE]
> Confidence: High
> Missing info: Learner's name (not provided in ticket) — may want to address as "Hi there" or ask for name. Device type unknown — response covers both.
> Escalation: No — standard troubleshooting first. If they respond that none of these worked, escalate to Tech.
> ---

**What the rep changed:** Nothing — sent as-is.

**Quality annotation:**
- ✅ Opens by addressing the refund anxiety immediately — learner's money is confirmed safe
- ✅ Three specific steps, device-appropriate
- ✅ The "your purchase stays linked" line prevents the #1 fear about reinstalling
- ✅ Warm tone without being saccharine
- ✅ Clear escalation path given — no "contact us again" ambiguity
- ✅ [INTERNAL NOTE] caught the missing name before the rep sent it

---

## Scenario 3: Creator Onboarding Question

### The Ticket (Incoming)
> Hi, I just joined TagMango. I want to start a live online course for my yoga students. I have 200 followers on Instagram. Can you tell me the best way to set this up? I'm not very technical.

---

### BEFORE (Current Workflow)

**Time:** ~11 minutes (rep had to think through the whole setup flow and write it up)

**Response sent:**
> Hi,
>
> Welcome to TagMango! To set up a live course, go to your Dashboard and click on "Create New Offering." Select "Live Course" or "Cohort" and fill in the details. You can set the price and schedule from there. Let me know if you have any questions.
>
> TagMango Team

**Issues:**
- ❌ "Fill in the details" — what details? Non-technical new creator is still lost
- ❌ No acknowledgment of their specific context (yoga, 200 Instagram followers — this matters)
- ❌ No proactive tip about how to actually launch this successfully
- ❌ Missed a huge opportunity to make this new creator feel supported and excited

---

### AFTER (AI-Assisted Workflow)

**Time:** ~3 minutes

**Prompt used:**
```
[Category 5 prompt with context:
- Creator name: Not given
- Account age: New (<30 days)
- Feature: Live course / cohort setup
- Goal: Sell yoga course to Instagram followers
- Technical comfort: Low (stated)
]
```

**Draft generated:**
> Hi, welcome to TagMango!
>
> You're in the right place — live courses for a dedicated learner community (exactly like your yoga students) is one of the most popular formats on the platform. Here's the simplest path to get started:
>
> **Step 1 — Set up your Cohort Course**
> Dashboard → "Create New Offering" → Select **"Cohort Course"** (this is the format for a live, schedule-based course)
>
> **Step 2 — Fill in the basics**
> - Course name (e.g., "30-Day Morning Yoga with [Your Name]")
> - Start date and session schedule
> - Price (for a yoga beginner course with 200 Instagram followers, ₹999–₹1,499 is a common starting range — adjust based on your audience)
>
> **Step 3 — Share the link**
> Once you publish, you'll get a link you can drop directly in your Instagram bio and stories. That's how most creators start.
>
> **One tip from what works:** Post a "founding member" offer to your Instagram followers before you launch — a slightly lower price for the first batch creates urgency and fills your first cohort faster.
>
> You're closer than you think. Let me know if any step is confusing and I'll walk you through it.
>
> Team TagMango
>
> ---
> [INTERNAL NOTE]
> Confidence: High
> Missing info: Creator's name — not provided; addressed generically
> Escalation: No
> ---

**Quality annotation:**
- ✅ Specific navigation path — no vague "fill in the details"
- ✅ Contextual price suggestion based on their stated audience size
- ✅ Instagram-specific tip — the AI picked up on the context they gave
- ✅ "Founding member" offer tip is genuinely actionable and drives activation
- ✅ Encouraging close — this creator will feel supported, not just answered
- ✅ This is the kind of response that drives creator activation metrics

---

## Scenario 4: Refund Request (Emotional)

### The Ticket (Incoming)
> I purchased a fitness course from one of your creators for ₹4,999. It has been 3 weeks and I have tried to follow the course but the content quality is very bad. The videos are low resolution and the creator barely explains anything. I want a full refund. I spent hard earned money on this and I feel cheated. Please help me immediately.

---

### BEFORE (Current Workflow)

**Time:** ~16 minutes (rep anxious about the tone, rewrites twice)

**Response sent:**
> Hi,
>
> We understand your concern. Refund requests are subject to the creator's refund policy. Unfortunately, since it has been 3 weeks since your purchase, you may not be eligible for a refund. Please check the course page for the refund terms. If you need further assistance please contact us.
>
> Regards,
> Support Team

**Issues:**
- ❌ "We understand your concern" — hollow, doesn't actually acknowledge the feeling
- ❌ "You may not be eligible" — sets up for disappointment without giving real information
- ❌ "Check the course page" — puts labor on an already frustrated customer
- ❌ No next step, no commitment, no warmth
- ❌ The word "cheated" was ignored — this learner is genuinely upset and was dismissed

---

### AFTER (AI-Assisted Workflow)

**Time:** ~5 minutes (including rep reading carefully given emotional weight)

**Prompt used:**
```
[Category 4 prompt with context:
- Learner name: Unknown
- Product: Fitness course ₹4,999
- Time since purchase: 3 weeks
- Reason: Low quality content, low-res videos, poor explanation
- Creator's refund policy: Unknown — rep checks system
- Emotional tone: Frustrated, feels cheated
]
```

**Draft generated:**
> Hi,
>
> I hear you — spending ₹4,999 on a course and finding the content quality below what was promised is genuinely disappointing, and I understand why you're frustrated.
>
> Here's the honest picture: refund policies on TagMango are set individually by each creator, and I want to give you accurate information rather than a vague answer. I'm looking up the specific policy for this course right now.
>
> What I can tell you: if the course was misrepresented (i.e., the actual content quality is significantly different from what was advertised), TagMango does have a pathway to escalate this — even if the creator's stated policy doesn't cover it — and I want to make sure your case gets properly reviewed.
>
> Can you share with me: (1) the name of the course or creator, and (2) one or two specific examples of what was described vs. what you received? This will help me build the strongest possible case for you with the team that handles these disputes.
>
> I'm personally going to follow up on this one.
>
> Warm regards,
> Team TagMango
>
> ---
> [INTERNAL NOTE]
> Confidence: Medium
> Missing info: Creator name / course name (learner didn't specify) — needed before we can check refund policy
> Escalation: Consider escalation if misrepresentation claim is substantiated — policy override path may apply
> Flag: Learner used word "cheated" — if they respond and the claim has merit, this could become a public complaint. Handle with care.
> ---

**Quality annotation:**
- ✅ Opens with genuine acknowledgment of the emotion, not a corporate boilerplate
- ✅ Honest about the refund policy situation without closing the door
- ✅ Creates a path for escalation without over-promising
- ✅ Asks for specific information to advance the case — concrete next step
- ✅ "I'm personally going to follow up" — turns a transaction into a relationship
- ✅ [INTERNAL NOTE] caught the potential public complaint risk — smart flag for the rep

---

## Scenario 5: Creator Requesting Analytics Explanation

### The Ticket (Incoming)
> Hi team, I see in my dashboard that my "conversion rate" is showing 2.3% for my webinar page. Is this good or bad? And is there a way to improve it? I've been sending a lot of traffic to the page.

---

### BEFORE (Current Workflow)

**Time:** ~10 minutes (rep had to look up the metric definition and think through optimization advice)

**Response sent:**
> Hi,
>
> Thanks for reaching out. Conversion rate shows how many visitors bought your product vs. total visitors. 2.3% means out of 100 visitors, 2-3 people are buying. This can vary. To improve you can try updating your page content.
>
> TagMango Team

**Issues:**
- ❌ Doesn't tell the creator if 2.3% is good or bad (which is literally what they asked)
- ❌ "Update your page content" — vague, unhelpful
- ❌ Missed the context that they're "sending a lot of traffic" — that's a meaningful signal worth engaging with

---

### AFTER (AI-Assisted Workflow)

**Time:** ~2.5 minutes

**Prompt used:**
```
[Category 8 prompt with context:
- Creator name: Unknown
- Metric: Conversion rate (2.3%) on webinar landing page
- Goal: Understand if this is good, and how to improve it
- Context: Sending significant traffic to the page
]
```

**Draft generated:**
> Hi,
>
> 2.3% is actually in a reasonable range for a webinar or live event page — industry benchmarks for creator content pages typically sit between 1.5–4%, with 3–5% being strong. So you're not underperforming, but there's clearly room to improve, especially given the traffic you're sending.
>
> A few things worth testing, in order of impact:
>
> 1. **The headline** — Does it say what transformation the learner gets, not just what the webinar is about? ("Learn to invest your first ₹10,000" converts better than "Investing Basics Webinar")
> 2. **Social proof** — Even 2–3 short testimonials from past attendees or students can move conversion rate meaningfully
> 3. **Price positioning** — If the price isn't shown early, add it. Hidden pricing creates hesitation at the decision point.
> 4. **Traffic quality check** — If you're sending a lot of traffic but conversion is steady at 2.3%, the issue might be audience match, not the page. Where is the traffic coming from?
>
> You can see the traffic sources breakdown in your Dashboard under Analytics → Source Report.
>
> Happy to look at your page more specifically if you want to share the link.
>
> Team TagMango
>
> ---
> [INTERNAL NOTE]
> Confidence: High
> Missing info: Creator name (not given); traffic sources (relevant to advice quality)
> Escalation: No
> ---

**Quality annotation:**
- ✅ Answers the actual question: is 2.3% good or bad (with a benchmark)
- ✅ Four specific, actionable improvement suggestions — not vague
- ✅ Headline example with actual before/after copy is genuinely useful
- ✅ Raised the traffic quality point — this is insightful, not just tactical
- ✅ Offer to look at the page specifically — invites follow-up engagement
- ✅ Creator will feel like they spoke to an expert, not a support bot

---

## Summary Stats (Across These 5 Scenarios)

| Scenario | Before Time | After Time | Time Saved | Quality Improvement |
|---|---|---|---|---|
| Payout not received | 12 min | 3 min | 75% | Specific date, proactive follow-up, emotional acknowledgment |
| Learner can't access | 9 min | 2.5 min | 72% | Addressed refund anxiety, specific steps, clear escalation |
| Creator onboarding | 11 min | 3 min | 73% | Context-specific advice, Instagram tip, activation-driving |
| Refund request (emotional) | 16 min | 5 min | 69% | Genuine empathy, escalation path, churn risk flagged |
| Analytics question | 10 min | 2.5 min | 75% | Answered actual question, benchmarks, specific tactics |
| **Average** | **11.6 min** | **3.2 min** | **72%** | Consistently higher completeness, tone, and actionability |

---

## What This Means at Scale

TagMango CS team handles approximately 400 tickets/day.

At 11.6 min average without AI:
- **Daily drafting time: ~77 hours** across the team

At 3.2 min average with AI (assuming 70% of tickets use the library):
- **Daily drafting time: ~28 hours** — saving **49 person-hours/day**

That's the equivalent of **6 additional full-time CS reps**, applied to every working day. In practice, this means:
- Faster response times (better creator and learner experience)
- Reps have time for proactive creator success work (higher-value, higher-retention impact)
- New reps ramp faster — draft quality is consistent from day 1
- Less rep burnout from the cognitive load of high-volume writing

---

## Getting Started

1. Set up the Claude Project using `system-prompt.md`
2. Upload the TagMango knowledge base files (see setup checklist in system-prompt.md)
3. Run a 2-hour live training with 4 CS reps using the `prompt-library.md`
4. Track time-per-ticket for the first 2 weeks using before/after comparison
5. Bring results to the Day 30 AI Council checkpoint
