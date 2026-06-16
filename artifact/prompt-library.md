# TagMango CS — AI Prompt Library
**Version:** 1.0  
**Last updated:** May 2026  
**Owner:** AI Council / CS Team Lead

This library covers the 12 most common ticket categories based on CS ticket volume analysis. Each entry gives you: the ticket pattern it handles, the prompt to paste into the Claude project, and notes on when to escalate manually.

**How to use:** Identify the ticket type → Copy the corresponding prompt → Replace the [BRACKETS] with actual content from the ticket → Claude drafts the response → Rep reviews, personalizes, sends.

---

## Category 1: Payout Not Received

**Volume:** ~18% of creator tickets  
**Avg time to resolve without AI:** 12–15 min  
**Target with AI:** 3–4 min

**Prompt:**
```
A creator has raised a ticket about not receiving their payout. Here are the details:

Ticket content:
[PASTE FULL TICKET HERE]

Additional context (fill in what you know from the system):
- Creator name: [NAME]
- Payout amount in question: [AMOUNT]
- Expected payout date: [DATE]
- Actual payout date (if shown in system): [DATE or "not showing"]
- Bank account verified: [YES / NO / UNKNOWN]
- Any recent account changes (bank update, KYC pending): [YES / NO / UNKNOWN]

Draft a response that:
1. Acknowledges the creator's concern and the business impact of delayed payouts
2. Gives them the most likely reason based on the context above
3. Tells them exactly what happens next (with realistic timeline)
4. Asks for any missing information needed to investigate

Flag for escalation if the payout is more than 10 business days overdue or if the amount is significant.
```

**Escalation note:** If system shows payout was disbursed but creator says they haven't received it, escalate to Finance — do not promise re-issuance.

---

## Category 2: Learner Can't Access Purchased Content

**Volume:** ~22% of learner tickets (highest volume)  
**Avg time to resolve without AI:** 8–10 min  
**Target with AI:** 2–3 min

**Prompt:**
```
A learner is unable to access content they've purchased. Here are the details:

Ticket content:
[PASTE FULL TICKET HERE]

Context:
- Learner name: [NAME]
- Content they purchased: [COURSE NAME / SESSION NAME]
- Device they're using: [MOBILE / WEB / UNKNOWN]
- Error message (if any): [MESSAGE or "none mentioned"]
- Purchase confirmed in system: [YES / NO / UNKNOWN]

Draft a response that:
1. Acknowledges their frustration warmly (they paid for this and can't access it)
2. Walks them through the standard troubleshooting steps for their device
3. Gives them a clear next step if troubleshooting doesn't work
4. Is written for someone who may not be very technically comfortable

If purchase is confirmed but content still inaccessible after troubleshooting, escalate to Tech.
```

**Note:** Always lead with troubleshooting (cache clear, incognito, app reinstall) before escalating — resolves ~70% of these tickets.

---

## Category 3: Live Session Technical Issue (During or After Session)

**Volume:** ~12% of creator tickets — highest urgency  
**Avg time to resolve without AI:** 15–20 min (high stress)  
**Target with AI:** 5 min

**Prompt:**
```
A creator is reporting a technical issue with a live session. This is HIGH URGENCY.

Ticket content:
[PASTE FULL TICKET HERE]

Context:
- Creator name: [NAME]
- Session that was affected: [SESSION NAME / DATE]
- Is the session ongoing right now? [YES / NO]
- Issue type: [AUDIO / VIDEO / ATTENDEES COULDN'T JOIN / RECORDING MISSING / OTHER]
- Number of learners affected (if known): [NUMBER or UNKNOWN]

Draft a response that:
1. Opens with urgency — acknowledge this is a serious issue affecting their business
2. If session is ONGOING: prioritize an immediate workaround (Zoom/Meet backup link, etc.) above everything else
3. If session is PAST: explain the investigation process and timeline for resolution/compensation
4. Do NOT promise compensation unless the TagMango policy explicitly covers it — instead, commit to "investigating what happened and following up"

Mark [ESCALATE] at the top if session is currently in progress.
```

---

## Category 4: Refund Request from Learner

**Volume:** ~9% of learner tickets  
**Sensitivity:** High — emotional, policy-dependent  
**Avg time to resolve without AI:** 15–20 min  
**Target with AI:** 5–7 min

**Prompt:**
```
A learner is requesting a refund. This requires careful handling.

Ticket content:
[PASTE FULL TICKET HERE]

Context:
- Learner name: [NAME]
- Creator / product they purchased: [NAME]
- Amount paid: [AMOUNT]
- Time since purchase: [DAYS]
- Reason given for refund: [REASON]
- Creator's refund policy (check in system): [POLICY or UNKNOWN]
- Learner's emotional tone in ticket: [FRUSTRATED / NEUTRAL / UPSET / UNKNOWN]

Draft a response that:
1. Acknowledges their request and the reason they gave
2. Explains clearly that refund policies are set by individual creators, not TagMango
3. Tells them exactly what the creator's policy says (if known)
4. Explains the next step: TagMango will reach out to the creator on their behalf if eligible
5. Is honest if the refund is unlikely — do not give false hope

Do NOT process a refund directly. Do NOT speak on behalf of the creator's intent.
If the learner is expressing extreme distress beyond just the refund, note it in [INTERNAL NOTE].
```

---

## Category 5: Creator Onboarding / Feature Question

**Volume:** ~15% of creator tickets  
**Opportunity:** High quality lift — new creators who get fast, clear help activate better  
**Avg time to resolve without AI:** 10 min  
**Target with AI:** 2–3 min

**Prompt:**
```
A creator is asking a question about how to use a TagMango feature or how to get started.

Ticket content:
[PASTE FULL TICKET HERE]

Context:
- Creator name: [NAME]
- Account age: [NEW (< 30 days) / ESTABLISHED]
- Feature they're asking about: [FEATURE NAME or infer from ticket]
- Their apparent goal: [what they're trying to achieve, if clear]

Draft a response that:
1. Answers their specific question with step-by-step clarity (numbered list if more than 2 steps)
2. Adds one proactive tip that helps them achieve their underlying goal better
3. Points to the relevant help center section if applicable
4. For new creators: ends with an encouraging note — they're building something real

Keep the tone peer-to-peer: knowledgeable colleague, not support robot.
```

---

## Category 6: Payment Failed / Checkout Error (Learner)

**Volume:** ~8% of learner tickets  
**Avg time to resolve without AI:** 8 min  
**Target with AI:** 2 min

**Prompt:**
```
A learner's payment failed or they hit an error at checkout.

Ticket content:
[PASTE FULL TICKET HERE]

Context:
- Learner name: [NAME]
- Product they were trying to buy: [PRODUCT NAME]
- Payment method: [UPI / CARD / NETBANKING / UNKNOWN]
- Error message shown: [MESSAGE or "none given"]
- Amount debited from their account? [YES / NO / UNKNOWN]

Draft a response that:
1. Clarifies whether money was actually debited (this is their primary fear)
2. Gives the most likely cause of the failure based on payment method
3. Gives them 2–3 things to try for the next attempt
4. Tells them to contact if the amount was debited but access not granted — that's urgent

If amount was debited and access not granted: flag [ESCALATE] for Finance + Tech.
```

---

## Category 7: Account Access / Login Issue

**Volume:** ~7% of all tickets  
**Usually self-solvable:** Yes, but people panic  
**Avg time to resolve without AI:** 6 min  
**Target with AI:** 90 seconds

**Prompt:**
```
A user (creator or learner) is having trouble logging in or accessing their account.

Ticket content:
[PASTE FULL TICKET HERE]

Context:
- User type: [CREATOR / LEARNER / UNKNOWN]
- User name: [NAME]
- Issue: [FORGOT PASSWORD / OTP NOT RECEIVED / ACCOUNT LOCKED / WRONG ACCOUNT / OTHER]
- Registered contact: [EMAIL / MOBILE / BOTH / UNKNOWN]

Draft a short, clear response with the exact steps to resolve. For OTP issues, include the note about checking spam and using the resend option after 30 seconds. For account locked, tell them the standard unlock process. Keep it under 100 words — they want a solution, not a paragraph.
```

---

## Category 8: Creator Asking About Analytics / Revenue Data

**Volume:** ~6% of creator tickets  
**Tone needed:** Respect their business context  
**Avg time to resolve without AI:** 8 min  
**Target with AI:** 2–3 min

**Prompt:**
```
A creator is asking a question about their analytics, revenue data, or dashboard metrics.

Ticket content:
[PASTE FULL TICKET HERE]

Context:
- Creator name: [NAME]
- Specific metric / report they're asking about: [METRIC or "unclear"]
- What they're trying to understand or do with this data: [GOAL or "unclear"]

Draft a response that:
1. Explains where to find the data they're looking for (exact navigation path)
2. Explains what the metric actually means if there's any common confusion around it
3. Notes any known data lag (e.g., analytics may have 24-hour delay)
4. If the data they want doesn't exist yet: acknowledge the gap honestly and offer the closest available alternative

Do not make up data or imply the platform tracks something it doesn't.
```

---

## Category 9: Community / Forum Issue

**Volume:** ~5% of tickets, growing  
**Context:** TagMango communities are creator-run spaces; moderation is creator's responsibility  
**Avg time to resolve without AI:** 10 min  
**Target with AI:** 3 min

**Prompt:**
```
A ticket about a community or forum issue on TagMango.

Ticket content:
[PASTE FULL TICKET HERE]

Context:
- Reporter: [CREATOR / LEARNER]
- Reporter's name: [NAME]
- Issue type: [CAN'T POST / COMMENT / MODERATION ISSUE / SPAM / ABUSIVE CONTENT / ACCESS PROBLEM]
- Community name / creator: [NAME]

If the issue is technical (can't post, access): draft standard troubleshooting + escalation path.
If the issue is a moderation/behavioral complaint from a learner: explain that community moderation is managed by the creator, and provide the path to report to the creator OR to TagMango if it violates platform terms.
If it involves potentially abusive or harmful content: flag [ESCALATE] — do not draft a standard response.
```

---

## Category 10: Creator Wants to Migrate / Export Data

**Volume:** Low (~2%) but high-stakes  
**Risk:** Churn signal  
**Avg time to resolve without AI:** 20 min (awkward conversation)  
**Target with AI:** 7–10 min (with escalation path)

**Prompt:**
```
A creator is asking about migrating their content, exporting data, or moving to another platform.

Ticket content:
[PASTE FULL TICKET HERE]

Context:
- Creator name: [NAME]
- What they want to export: [LEARNER LIST / CONTENT / REVENUE DATA / ALL]
- Any reason given: [REASON or "none"]
- Creator's current tier/status: [HIGH VALUE / MID / NEW / UNKNOWN]

Draft a response that:
1. Does NOT sound defensive or retention-desperate
2. Clearly explains what can be exported and how
3. Is genuinely helpful — if they want to leave, make it easy; that's the right thing to do
4. Does NOT offer discounts or retention deals in this message (that should be a separate human-led conversation)

Add [INTERNAL NOTE]: Flag this to CS lead for a retention conversation — do not action that in the ticket response itself.
```

---

## Category 11: Billing / GST Invoice Request

**Volume:** ~4% of creator tickets  
**Usually:** Straightforward but creators need accurate documentation for their taxes  
**Avg time to resolve without AI:** 6 min  
**Target with AI:** 90 seconds

**Prompt:**
```
A creator is requesting a GST invoice or billing documentation.

Ticket content:
[PASTE FULL TICKET HERE]

Context:
- Creator name: [NAME]
- Time period / specific transaction: [PERIOD or TRANSACTION]
- They have GST registration: [YES / NO / UNKNOWN]

Draft a short response explaining:
1. Where to find invoices in the Creator Dashboard (Billing section)
2. The download process
3. If they need a custom invoice or their GSTIN added: what to send to whom

Keep it under 80 words. This is a how-to ticket, not an emotional one.
```

---

## Category 12: General Feedback / Feature Request

**Volume:** ~5% — but strategically valuable  
**Opportunity:** Turn feedback into product insight AND make the creator feel heard  
**Avg time to respond without AI:** 5 min  
**Target with AI:** 90 seconds

**Prompt:**
```
A creator or learner has sent in a feature request or general feedback.

Ticket content:
[PASTE FULL TICKET HERE]

Context:
- Sender: [CREATOR / LEARNER]
- Sender's name: [NAME]
- Feature/feedback topic: [TOPIC]
- Tone of message: [ENTHUSIASTIC / FRUSTRATED / NEUTRAL]

Draft a response that:
1. Thanks them genuinely — this is exactly the kind of input that shapes the product
2. Confirms their feedback has been logged with the product team
3. Does NOT promise a timeline or imply the feature will be built
4. If the feature already exists: tell them! Give the navigation path.
5. For frustrated feedback: acknowledge the gap before pivoting to the positive

Add [INTERNAL NOTE]: Tag this feedback for the weekly product feedback digest. Include the core request in plain language.
```

---

## Tips for Better Drafts

**Give more context, get better drafts.** The more you fill in the [BRACKETS], the less the rep has to edit. An incomplete prompt produces a generic draft; a complete prompt produces something nearly send-ready.

**Emotional tone matters.** Always note the emotional register of the ticket. Claude calibrates response warmth based on this signal.

**Check the [INTERNAL NOTE] section.** This is where Claude flags uncertainty, missing information, and escalation triggers. Don't skip it.

**Iterate the prompts.** If a prompt consistently produces drafts that need heavy editing, bring the pattern to the next AI Council meeting. The library is a living document.
