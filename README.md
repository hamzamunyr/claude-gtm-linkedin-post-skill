# Claude GTM LinkedIn Post Skill

A Claude skill that writes, scores and improves LinkedIn posts using patterns from **881 top-performing posts** by 30 creators in GTM engineering, B2B sales, outbound and AI.

Built for GTM engineers, outbound agencies, founders and B2B marketers who want LinkedIn posts that bring inbound leads.

It doesn't guess what works. Every rule comes from measuring each post against its own creator's median post, so a big account and a small account are judged the same way.

## What it does

- Picks the right post format for your goal (leads, followers, authority or trust)
- Writes 5 hooks from proven hook types and ranks them
- Drafts the full post in the structure top creators use
- Picks the CTA that fits your goal
- Writes a visual brief for the image
- Scores the post out of 100 and fixes the weak spots
- Writes the first comment and the DM scripts for people who comment

## What the data showed

| Finding | Number |
|---|---|
| "Comment a keyword for a free resource" CTA | **3.05x** median multiplier, 263 median comments |
| "I built X inside [tool]" hooks reaching the top quarter | **39%** (baseline 25%) |
| Pain callout hooks reaching the top quarter | **14%** |
| Fear of missing out posts reaching the top quarter | **8%** |
| Best length | **150 to 250 words** (2.1x) |
| Posts over 400 words | 1.6x |
| Best image style | **Tool/UI mockup** (2.65x) |
| Weakest image style | Chart (1.3x) |
| Hashtags in top posts | median **0** |

Full breakdown: [`gtm-linkedin-post-skill/references/data-insights.md`](gtm-linkedin-post-skill/references/data-insights.md)

## Files

```
gtm-linkedin-post-skill.zip     Ready to upload to Claude.ai
gtm-linkedin-post-skill/
  SKILL.md                      Main instructions and workflow
  references/
    data-insights.md            The numbers behind every rule
    hook-library.md             8 hook types with fill-in templates
    post-formats.md             12 proven post skeletons
    cta-playbook.md             CTAs, P.S. lines, first comments, DM scripts
    visuals.md                  Which images work and how to brief them
    scorecard.md                100-point pre-publish check
```

## Install

### Option 1: Claude.ai (web, desktop or mobile app)

1. Download **[gtm-linkedin-post-skill.zip](gtm-linkedin-post-skill.zip)** from this repo (click the file, then the download button). Do not unzip it.
2. In Claude, go to **Settings > Capabilities** and turn on **Code execution and file creation**. Skills need it.
3. Go to **Customize > Skills**.
4. Click **+**, then **Create skill**, then **Upload a skill**.
5. Upload the ZIP file.
6. Make sure the skill's toggle is on.

That's it. Claude will use the skill on its own whenever you ask for a LinkedIn post. You can also call it by name: "Use the GTM LinkedIn post skill to write a post about..."

On Team or Enterprise plans, an owner may need to turn on Skills in the organization settings first.

**Why use the ZIP and not GitHub's "Download ZIP" button?** Claude needs a folder named exactly `gtm-linkedin-post-skill` with `SKILL.md` inside it. GitHub's download adds `-main` to the folder name, so the upload fails. The ZIP in this repo is already packaged the right way.

### Option 2: Claude Code

```bash
git clone https://github.com/hamzamunyr/claude-gtm-linkedin-post-skill.git
mkdir -p ~/.claude/skills
cp -r claude-gtm-linkedin-post-skill/gtm-linkedin-post-skill ~/.claude/skills/
```

Restart Claude Code and run `/skills` to check it's loaded. If you already added the skill on Claude.ai, it also syncs into Claude Code when you sign in with the same account.

### Option 3: Any other AI chat

Open `gtm-linkedin-post-skill/SKILL.md`, paste it into the chat, then paste the reference files it mentions. Then ask for your post.

## Use it

Just ask:
- "Write a LinkedIn post about the Clay workflow I built for lead scoring"
- "Give me 5 hooks for a post about my free cold email template"
- "Score this LinkedIn post and fix it: [paste draft]"
- "Turn this result into a lead magnet post: 41 meetings from 2,300 prospects"

## Method

1. Collected each creator's recent posts and kept their top 30 by engagement (likes + 3x comments + 2x reposts).
2. Computed each post's multiplier against its creator's median.
3. Classified every post by hook type, body format, CTA, emotion, length, formatting and media.
4. Compared what shows up in the top quarter vs the bottom quarter, then read the top posts by hand to pull out the structures.

The skill contains patterns and templates only. It does not include anyone's original posts.

## Also by me

- [claude-cold-email-skill](https://github.com/hamzamunyr/claude-cold-email-skill): cold emails built on sales psychology

## License

MIT
