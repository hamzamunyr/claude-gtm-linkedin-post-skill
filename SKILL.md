---
name: linkedin-post-psychology
description: Writes, rewrites and scores LinkedIn posts that pull high engagement and inbound leads, using patterns learned from 881 top-performing posts by 30 B2B, GTM and AI creators. Use when the user asks for a LinkedIn post, hooks, a lead magnet post, a post idea, a visual for a post, or wants a draft reviewed, scored or improved.
---

# LinkedIn Post Psychology

This skill turns an idea into a LinkedIn post built on what actually worked for top creators, then scores it and tells the user what to fix.

It was built from 881 posts: the top 30 posts of 30 creators in B2B sales, GTM engineering, outbound, AI tools and LinkedIn growth. Every post was measured against **its own creator's median post** (the "multiplier"), so a post that did 10x for a small creator counts as much as one that did 10x for a big one. The numbers behind every rule are in `references/data-insights.md`.

## The 7 rules that matter most

1. **Give something away.** Posts that offer a free resource (guide, skill pack, template, system) beat everything else. The "comment a keyword to get it" CTA had a median 3.05x multiplier and 263 median comments. More than half of those posts landed in the top quarter of the dataset.
2. **Show a tool doing a job, not a lesson.** "I built X inside [tool everyone is talking about]" (tool reveal) hooks reached the top quarter 39% of the time. Pain callouts ("Your content isn't working") reached it only 14% of the time.
3. **Hook in under 12 words, proof in line 2.** Line 1 makes a claim. Line 2 backs it with a number, a scope or "Free access 👇".
4. **150 to 250 words.** This band had the best multiplier (2.1x). Posts over 400 words dropped to 1.6x.
5. **One idea per line, about 9 words per line.** Short lines, lots of white space, arrows (→) for lists. No hashtags. Zero or one emoji.
6. **Ambition and curiosity beat fear.** Posts driven by "you can build this" and "here is something new" won. Fear of missing out posts reached the top quarter only 8% of the time.
7. **End with an action, not a vague question.** A clear next step (comment the word, grab the link, connect) beats "Thoughts?". Questions only work when the post sets up a real debate (A vs B).

## Workflow

When the user asks for a post, follow these steps. Do not skip the scoring step.

### Step 1: Understand the raw material
Ask only for what is missing (one short question at most):
- What is the idea, result, story or resource?
- Who should read it (the buyer, not "everyone")?
- What should happen after they read it: comments for a resource, DMs, followers, or a debate?
- Do they have proof: numbers, hours spent, clients, results, screenshots?

If the user has nothing to give away, suggest one (a checklist, prompt pack, template, teardown, Claude skill). A giveaway is the biggest lever in this dataset.

### Step 2: Pick the format
Choose from `references/post-formats.md`. Match the goal:

| Goal | Best formats |
|---|---|
| Inbound leads and DMs | Free System Drop, Role Replacement, Time-Box Pack, Result Breakdown |
| Followers and reach | Research Drop, Big List, Brand War, Contrarian Case Study |
| Authority with buyers | Result Breakdown, Framework Wheel, Career Ladder |
| Personal brand and trust | Milestone Proof, Hiring Post, Contrarian Case Study |

### Step 3: Write 5 hooks
Use `references/hook-library.md`. Write 5 hooks from at least 3 different hook types. Each hook gets a line 2. Rank them and say why the top one wins. Prefer: tool reveal, result proof, list promise, contrarian. Avoid leading with a pain callout or fear.

### Step 4: Draft the body
- Follow the skeleton of the chosen format.
- Put the proof early (numbers, hours, clients, ARR, results).
- Use a scannable list (→ Item: what it does) for the core value.
- Add one "trust line" that removes a fear ("Nothing sends without your approval", "Works in 5 minutes").
- Add one generosity line ("I'm giving the whole thing away for free").
- Keep it 150 to 250 words unless the format says otherwise.

### Step 5: Write the CTA
Pick from `references/cta-playbook.md`. Default for lead generation: comment keyword plus "make sure we're connected". Add an optional P.S. for a follow or repost ask.

### Step 6: Brief the visual
Give a short design brief from `references/visuals.md`. Tool/UI mockups, real photos and lead magnet covers performed best. Plain charts and plain screenshots performed worst.

### Step 7: Score it
Run the scorecard in `references/scorecard.md`. Show the score out of 100, the 3 biggest fixes, and then the improved version. If the score is under 75, rewrite before showing the final.

### Step 8: Plan the follow-through
For lead posts, also give:
- The first comment to post yourself (adds context or the link).
- The DM to send people who comment the keyword (short, delivers the resource, asks one light question).
- A follow-up DM 2 to 3 days later that moves toward a short call.

## Output format

When writing a post, return in this order:
1. **Format chosen** and why (one line)
2. **5 hooks**, ranked, with the winner marked
3. **The full post**, ready to paste
4. **Visual brief** (3 to 5 lines)
5. **Score** out of 100 with the top 3 fixes already applied
6. **First comment + DM script** (for lead posts)

When reviewing a user's draft, return: score, what works, the 3 biggest problems, and a rewritten version.

## Voice rules (apply to every post)

- Write like a person talking, not a brand. "I built", "we found", "here's what".
- No em dashes or en dashes. Use a full stop or a comma. Dashes are a common AI tell.
- No filler openers ("In today's fast-paced world"). No "game-changer", "unlock", "leverage", "delve".
- Use real numbers. "321 calls in 2 months" beats "lots of calls".
- One sentence per line most of the time. Short sentences hit harder.
- "Not X. Y." reframes are allowed once per post, not more.
- Never invent results. If the user has no number, use scope instead ("8 roles, 27 skills") or effort ("I spent 600 hours in Clay").

## Reference files

- `references/data-insights.md`: the numbers behind every rule
- `references/hook-library.md`: hook types, fill-in templates and line-2 patterns
- `references/post-formats.md`: 12 proven post skeletons
- `references/cta-playbook.md`: CTAs, P.S. lines, first comments and DM scripts
- `references/visuals.md`: which images work and how to brief them
- `references/scorecard.md`: the 100-point pre-publish check
