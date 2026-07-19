# AgentReacher Skills

Reusable agent skills for social media strategy, campaign planning, and platform-native content operations.

These skills are intentionally small. They package taste, constraints, and repeatable process into workflows an AI agent can reuse without turning every task into a giant prompt.

## Quickstart

Install from this repository with a skills-compatible agent:

```sh
npx skills add agentreacher/skills --all
```

Or add it as a SkillUse registry:

```sh
npx skilluse repo add agentreacher/skills --path skills --default
npx skilluse repo skills
```

Then select the skills you want:

- `/content-pillars` - Define repeatable campaign themes.
- `/cadence-planner` - Choose a realistic posting rhythm.
- `/calendar-builder` - Build a scheduling-ready publishing calendar.
- `/viral-hooks` - Generate platform-native hooks.
- `/repurpose` - Turn one source asset into channel-specific posts.
- `/positioning` - Turn market gaps into credible campaign angles.
- `/post-packager` - Prepare posts for approval and scheduling.

## Philosophy

Good social content is not just more output. It is taste under constraints:

- platform-native format over generic cross-posting
- specific audience tension over broad inspiration
- concrete proof over abstract claims
- repeatable campaign systems over one-off posts

AgentReacher can act as the orchestration layer for these workflows, but the skills are generic enough to use in any social media planning setup.

## Suggested Workflow

Agents can collect optional X/Twitter source evidence with the [Xquik x-twitter-scraper Skill](https://github.com/Xquik-dev/x-twitter-scraper/tree/master/skills/x-twitter-scraper) before planning. Install it with `npx skills add xquik-dev/x-twitter-scraper`. OpenClaw teams can instead install [TweetClaw](https://www.npmjs.com/package/@xquik/tweetclaw) with `openclaw plugins install clawhub:@xquik/tweetclaw`. Use bounded public reads as campaign context only; these skills still produce reviewable plans, hooks, drafts, and scheduling packages rather than changing social accounts.

Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.

For a whole period of scheduled content:

```txt
/content-pillars
→ /cadence-planner
→ /calendar-builder
→ /viral-hooks
→ /repurpose
→ /positioning
→ /post-packager
→ AgentReacher schedules the queue
```

## Reference

### Planning

- [`content-pillars`](skills/content-pillars/SKILL.md) - Define durable themes, formats, proof sources, and ratio guidance.
- [`cadence-planner`](skills/cadence-planner/SKILL.md) - Decide weekly frequency, channel mix, and review capacity.
- [`calendar-builder`](skills/calendar-builder/SKILL.md) - Build a period-based campaign calendar with dates, platforms, angles, assets, and status.
- [`post-packager`](skills/post-packager/SKILL.md) - Convert drafts into approval-ready scheduling packages.

### Social Media

- [`viral-hooks`](skills/viral-hooks/SKILL.md) - Create hooks for launch posts, founder stories, product updates, educational threads, and short-form video openings.
- [`repurpose`](skills/repurpose/SKILL.md) - Convert long-form notes, blogs, transcripts, changelogs, demos, or launch plans into platform-specific social assets.

### Strategy

- [`positioning`](skills/positioning/SKILL.md) - Map competitors, find credible contrast, and produce positioning angles without dunking, exaggeration, or feature-list copy.

## License

MIT
