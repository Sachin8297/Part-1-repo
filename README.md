# Part 1 — All Work Screen Redesign

## Run it

```bash
cd part1
python3 -m http.server 8000
# or: npx serve .
```
Then open http://localhost:8000.

---

## The 3 questions a person at 10 am wants answered

1. **What is blocked or urgent right now?**  
   Blocked tasks stop everyone downstream. Urgent items have hard deadlines. These need to be found in under two seconds — not hunted through 50 same-weight rows.

2. **What is overdue, and by how much?**  
   "Overdue" is different from "due soon." An overdue item is already a problem; a due-soon item is a warning. Mixing them hides the real fires.

3. **Who is waiting on client review, and what is due today?**  
   "Client review" items are out of the team's hands — they're waiting on someone else. "Due today" items are the last-hour crunch. Both need to be visible without scrolling.

---

## What I removed, grouped, and moved — and why

### Removed
- **Priority text as a plain column.** "normal / high / urgent" in a text column adds no visual weight. Urgency is now shown as a coloured left border on the card and a badge — you see it before you read.
- **The status column as raw text.** Status is now a coloured pill badge. Reading "in_progress" in a plain cell takes longer than reading a purple "In Progress" pill.
- **Flat list order.** The original sorted by ID, which is arbitrary. I sort by severity: blocked → urgent → overdue → due today → in progress → review → to do → done.

### Grouped
- **Eight auto-sections by urgency tier.** The screen now has named, labelled lanes: Blocked / Urgent / Overdue / Due Today / In Progress / Awaiting Review / To Do / Done. The counts in each section heading let you assess the board without reading every card.
- **Summary bar at the top.** Eight clickable numbers answer the first three questions in one line. You see: 🚨 Urgent · 🔴 Blocked · ⏰ Overdue counts before scrolling at all. Click one to filter to that tier.

### Moved
- **Owners to the bottom right of each card.** Initials are compact; the most important information (title, status, due date) goes top-left. Owners are secondary context.
- **Due date to the bottom left** with colour coding: red = overdue, amber = due today, grey = upcoming.
- **Client and job type to a secondary chip row** inside the card. They're needed but not at a glance — grouping them reduces visual noise without losing the information.

### Added (not in original data, but needed)
- Nothing removed from the data. I added `blockReason` to no field — I only display what exists.
- **Three view states** (Normal / Empty / Overloaded ×5) switchable with one click.
- **Light and dark themes** using CSS custom properties, respecting the OS preference on load.
- **Responsive card grid** that collapses to a single column on phones.
- **Tooltips on owner avatars** showing full name and role.

---

## AI usage note

Both parts were fully built using Kiro (an AI-powered IDE). I directed the design decisions — what to cut, what visual weight to give each status tier, and how to structure the grouped sections — and the AI wrote the HTML/CSS/JS. I reviewed and approved every file before deployment.
