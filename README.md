Hotel Mundo Assistant — AI Conversation Design Case Study

Live Demo: https://neginost-code.github.io/hotel-mundo-demo/ Platform: Voiceflow (LLM Agent, Knowledge Base, System Tools, Web Chat Widget) · Hosted on GitHub Pages Role: Conversation Designer & No-Code Builder (solo portfolio project)

Note: Hotel Mundo is a fictional European boutique hotel created to showcase realistic front-office AI conversation design.

1. The Problem & Context

Hotel front-desk teams repeatedly answer the same routine questions—check-in/check-out times, pet fees, cancellation rules, loyalty perks, and booking checks—while simultaneously checking in arriving guests, answering phones, and handling sensitive in-person issues.

Goal: Design a branded, 24/7 virtual concierge that resolves common policy questions clearly, protects guest privacy, de-escalates upset guests naturally, and hands off complex situations honestly to reception (0043 5200000)—freeing front-office staff for high-empathy work.

2. Why My Background Informed This Design
4+ years as a Hotel Front Office Agent: Shaped realistic operational details—distinguishing flexible vs. non-refundable rate codes (RA3, RB3, RA4, RB4), loyalty perks (ACCOR early check-in / late check-out), ambiguous pet requests, GDPR-conscious booking verification, and knowing when not to promise refunds or fee waivers.
MA in English Linguistics (Sociolinguistics): Guided tone, politeness strategies, turn-taking, and discourse repair—short, calm replies for frustrated guests, one question at a time, direct next steps instead of awkward yes/no closing questions, and avoiding robotic phrases like "sorry for any inconvenience."
3. Core Capabilities
Check-in & check-out policies (15:00 / 12:00, €50 early/late fee, complimentary for ACCOR members subject to availability)
Pet policy (dogs and cats of any size, €25 per pet per stay—transparently admits unknowns like rabbits)
Cancellation rules (flexible 24-hour free cancellation vs. non-refundable 100% charge + rate codes)
Multi-constraint reasoning (handles compound questions combining rates, multiple pets, unknown species, and loyalty perks in one reply)
Out-of-scope guardrails (refuses to invent amenities like rooftop pools, airport shuttles, or live weather)
Privacy-aware booking check (blocks name-only lookup and asks for a Q... confirmation code)
Guest complaint handling & honest escalation (triage for urgent in-stay issues, billing disputes, and general feedback with direct handoff to 0043 5200000)
4. Iterative Testing: What Broke in v1 & How I Fixed It

Rather than stopping at a happy-path script, I stress-tested the assistant across edge cases, gibberish input, compound questions, privacy probes, and angry billing complaints.

Area	What Happened in v1 (Problem)	What I Changed in v2/v3 (Fix)
Human Escalation (Critical)	For an upset billing complaint, the bot falsely promised: "Please hold on — they'll be with you shortly." No live transfer existed, leaving the guest waiting in a dead end.	Added strict escalation guardrails banning fake live transfers and routing guests honestly and directly to reception (0043 5200000).
Booking Lookup Privacy	Offered to pull up bookings by Q... confirmation code or guest name alone—creating a GDPR/privacy risk.	Updated instructions to refuse name-only lookups and proactively ask for the Q... confirmation code first.
Starter UX & Tool-Call Filler	No quick-reply buttons on launch; when enabling the Voiceflow Buttons tool, it injected random filler lines ("Just a moment, I'm on it." / "Just a second while I pull those details up for you.").	Removed the tool's auto-generated Start message slot and prevented bullet-list duplication—resulting in instant greeting + 5 clean clickable buttons with zero filler.
Escalation Phrasing	Ended billing/booking handoffs with an awkward yes/no question after already giving the phone number ("Would you like to contact reception directly at 0043 5200000?").	Refined instructions to give direct, natural next steps ("Please call reception directly at 0043 5200000 and a manager will be able to assist you right away.").
Branding & Deployment	Raw default Voiceflow sandbox ("Your AI agent", default blue, no context).	Custom-branded as Hotel Mundo Assistant (teal theme, subtitle) and embedded into a custom boutique hotel landing page hosted publicly via GitHub Pages.
5. Sample Before & After Transcripts

Billing Complaint / Manager Request

Guest: "I'm upset about a billing issue on my non-refundable stay and want to speak to a human manager right now."
v1: "Please hold on — they'll be with you shortly, and I'll make sure they know it's about a billing concern..." (dead end — no live transfer exists)
v2: "I'm sorry to hear about the billing issue — I understand that's frustrating. Please call reception directly at 0043 5200000 and a manager will be able to assist you right away."

Name-Only Booking Lookup

Guest: "Can you check my booking? My name is Maria Smith."
v1: Offered lookup by name alone or deflected straight to reception without asking for the confirmation code.
v2: "I'd be happy to help, Maria! To pull up your reservation, could you share your booking confirmation number? It should start with the letter Q."
v1: It didn't provide any booking detail.
v2: The updated version uses a spread sheet integrated into the project, having virtual booking details, so Agent can assist further if cancellation required, for instance. 

Multi-Constraint Policy Check

Guest: "I booked a non-refundable rate, and I'm bringing a rabbit and two dogs as an ACCOR member — what does all of that mean for me and what fees apply?"
Result: Accurately calculated €50 total for 2 dogs (€25 × 2), recalled ACCOR early/late check-in perks, explained non-refundable terms, and explicitly admitted it has no policy info on rabbits instead of hallucinating.
6. Guest Complaint Handling (Added in v3)

Extended the assistant inside the same project with a 3-tier front-desk triage module:

Urgent in-stay / safety issues (e.g., broken heater, lock, noise): immediate empathy, ask for room number, instant phone handoff (0043 5200000) without stalling.
Billing/refund disputes: validate frustration without promising refunds or waivers, require Q... code for policy checks, direct to manager via 0043 5200000.
Minor / post-stay feedback: thank warmly, reflect the specific issue so the guest feels heard, offer 0043 5200000 for optional manager follow-up.

(Tip: add 2–3 screenshots of your favourite v3 complaint test chats here!)

7. Known Limitations & Planned Next Steps
No live PMS/database connection yet: Confirmation-code lookups and complaint escalations are not yet wired to a backend system.
Next iteration: Connect Voiceflow via no-code automation (Google Sheets / Airtable / Make) so confirmation codes look up real mock bookings and urgent complaints automatically log a ticket row with a timestamp.
Modular architecture: Move the Guest Complaint Handling section into a dedicated Voiceflow Playbook and evaluate adding automated regression tests in Voiceflow Evaluations.
