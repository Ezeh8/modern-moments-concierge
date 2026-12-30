# Modern Moments Concierge

A guided wedding-venue concierge, built solo on Agentplace for Agent Games: Main Street Edition.
Concept demo for Modern Moments (Gilbert, Arizona). Not affiliated with the venue.

Live: https://zs7cownudkze.run.agentplace.io

## The problem
Couples start planning with questions they cannot put into words yet: how many guests, what budget, what style. Venue coordinators spend their first calls drawing that out.

## What the agent does
It does a coordinator's pre-tour work in one guided flow:
1. Door page: a seal opens the doors and starts the plan.
2. Basics: guest count, date and budget range.
3. Feel: three short questions that read the couple's mood, style and colours.
4. Taste: a mood board where the couple picks 4 of 28 inspiration photos.
5. Snapshot: a summary of their day with the venue's published rates.
6. Booking: a tour request form with consent.
7. Board and Partners: their plan, plus trusted local vendors with real links.
8. Confirmation: one tap sends the team a ready request and the couple a copy.

## Guardrails
- Answers from the venue's published rates and stays on wedding planning; off-topic questions are brought back to the plan.
- The tour request goes to the builder's inbox, never to the venue. The guest copy goes only to the address the guest types.
- A disclaimer and an Agent Games badge show on the first page, and fine print shows on the booking, confirmation and received pages.
- The chat bar hides on the last two pages, and the site returns to the door after 90 seconds of no activity.

## Design decisions
- One idea (the doors and seal) and one warm palette across the flow.
- Separate layouts for desktop and phone, such as a 2 x 2 partners grid on phone.
- Consistent buttons: hollow, blue on hover, yellow when selected.
- Keyboard focus is visible on form fields.
- The main cards have a floral vine border, with a flower in each corner, drawn in CSS (`floral-border.css` in this repo).
- Photos on the mood board can be enlarged, so a client can look closely before choosing.

## How it was built and checked
Built through step-by-step Agentplace builder prompts, each with a scope line (what must not change) and a check list for desktop and phone. After each publish, the live site was re-read and checked at desktop and phone widths before the next change. The email routing was confirmed by a server audit.

## Next improvements
Sources shown on each answer, a running price estimate, a visible progress bar, and a planning checklist.

## Stack
Agentplace (React front end and hosted agent), Bricolage Grotesque and Figtree.

Built by Ezeh Ikenna ~ https://www.ezehkena.com/
