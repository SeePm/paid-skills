# SeePM skills for media planners

A small set of skills for the work a media planner does every day. They give your AI the way a senior planner works: start from what the business needs, check the account against it, and say what to do first in a few lines.

They are method, not a full marketing library. The platform details come from your model and from the data you connect.

## Get them

Add Media Planner from the Claude plugin directory, or take one skill at a time from [seepm.app/skills](https://www.seepm.app/skills), which also covers Claude Code, Codex and the Claude app.

## The skills

The main path runs brief, plan, setup check or audit, then present.

| Skill | What it does |
|---|---|
| `media-brief` | Finds the real outcome the business needs and the platform signal that tracks it |
| `media-plan` | A plan from that outcome: where demand is, what each piece optimizes for, whether it can learn on its budget, what to test |
| `media-setup-check` | Before the first campaign spends: account choices that can't change later, measurement (pixel, server events, which conversion feeds bidding), delivery defaults, ready / fix / missing |
| `media-audit` | Quick audit: is each campaign buying the right outcome, then six fast lenses, ranked by money at stake. One page per network: Google, Meta, TikTok, Apple, LinkedIn, X, Reddit, Pinterest, ChatGPT |
| `media-present` | The findings as a short ranked list: issue, what to expect, why, fix |

Two more run only when you ask for them:

| Skill | What it does |
|---|---|
| `media-critique` | Does the work hold up on its evidence? Weak points and what would settle each |
| `media-challenge` | Is the direction right? The strongest case against and the cheapest way to find out |

## Data

They work with exported reports, and better connected to live data: [SeePM](https://www.seepm.app), a platform's own MCP, or a reporting connector such as Supermetrics.

## Contributing

Before opening a pull request, check the format: each skill is a folder in `skills/` with a `SKILL.md` that starts with frontmatter, its `name` matches the folder (lowercase words joined by hyphens, at most 64 characters), its `description` says what it does and when to use it (at most 1,024 characters), the file stays under 500 lines, and every linked reference exists, one level deep in `references/`.

Platform pages state only what each platform documents publicly. A fact without an official source does not go in. Cite the source in plain text, such as the help center and article number, not as a link.

## License

Apache-2.0
