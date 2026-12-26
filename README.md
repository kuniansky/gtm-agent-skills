# GTM skills: SEO & AEO, and cold email

Two portable agent skills for people who write, audit, or plan search content and cold outbound. They follow the open [Agent Skills](https://agentskills.io/specification) format: a folder, a `SKILL.md` with `name` and `description`, and a `references/` playbook. The same folders work in Grok Bot, OpenAI Codex, Claude Code, and Cursor.

They exist because most SEO and cold-email advice online is a tactic list with unverified case-study numbers attached. These skills keep the useful plays, label every figure as source-claimed, and put the rules that stop bad output in front: no invented facts, no date bumps on unchanged pages, no meeting ask in the first email, and no send without a human.

## What's inside

| Skill | Use it when you are |
|---|---|
| [`seo-aeo-best-practices`](skills/seo-aeo-best-practices/SKILL.md) | Writing, auditing, or planning SEO or AI-search content: page type, comparison and alternatives pages, citations in AI Overviews, ChatGPT, or Perplexity, Search Console quick wins, refreshes and dates, internal links, local SEO, `llms.txt` |
| [`cold-email-best-practices`](skills/cold-email-best-practices/SKILL.md) | Writing or reviewing cold emails, sequences, offers, subject lines, reply handling, deliverability, list slices, or a signal-based first email |

Each `SKILL.md` is short enough to act on when it loads. The playbook next to it has the checklists, templates, prompts, and source notes.

```
public-gtm-skills/
├── README.md
├── LICENSE
└── skills/
    ├── seo-aeo-best-practices/
    │   ├── SKILL.md
    │   └── references/
    │       └── seo-aeo-playbook.md
    └── cold-email-best-practices/
        ├── SKILL.md
        └── references/
            └── cold-email-playbook.md
```

## What the skills insist on

**SEO and AEO.** AI search is mostly the same work as Google search. Match the page type the results already reward, answer the question in a self-contained block, and add one thing the current results don't have. Refresh a page when the facts or the data say it's stale, not on a calendar. Change the visible date only after a real edit. Treat `llms.txt` and markdown copies as optional for other agents, never as a Google ranking lever.

**Cold email.** The offer and the list do more than the first line. Keep the first email short, plain, and useful, and don't ask for a meeting until they reply. Common triggers such as hiring or funding are for choosing who to email, not for opening with "Saw your...". Every follow-up adds something new. Replies get sorted and drafted, then a person approves the send.

## Install

Copy the skill folder, including `references/`. Don't copy only `SKILL.md`, or the playbook won't be there when the agent looks for it.

From the root of this repository:

### OpenAI Codex

Codex loads skills from `.agents/skills` in the current directory, parent directories up to the repository root, and from the user folder `$HOME/.agents/skills`. Official docs: [Build skills](https://developers.openai.com/codex/skills).

User-wide, available in every project:

```bash
mkdir -p ~/.agents/skills
cp -R skills/seo-aeo-best-practices skills/cold-email-best-practices ~/.agents/skills/
```

One repository only:

```bash
mkdir -p .agents/skills
cp -R skills/seo-aeo-best-practices skills/cold-email-best-practices .agents/skills/
```

`~/.codex/skills` is an older user location. Codex still reads it for compatibility, but new installs should use `~/.agents/skills`.

In Codex CLI or the IDE extension, run `/skills` or type `$` and the skill name. Codex CLI 0.176 and later lists skill names without descriptions by default, so these names are written to describe the job. If a new skill doesn't show up, restart Codex.

### Grok Bot

Grok Bot uses the same `SKILL.md` format. Add each skill to your Grok Bot skill library: use the `name` and `description` from its frontmatter, the markdown body of `SKILL.md`, and keep `references/` with the skill so the playbook stays available. If you keep skills as files, the shared folder Codex and Cursor both read is `~/.agents/skills/`.

### Claude Code

Personal, every project:

```bash
mkdir -p ~/.claude/skills
cp -R skills/seo-aeo-best-practices skills/cold-email-best-practices ~/.claude/skills/
```

One project:

```bash
mkdir -p .claude/skills
cp -R skills/seo-aeo-best-practices skills/cold-email-best-practices .claude/skills/
```

Claude Code also discovers project skills in `.claude/skills/`. Invoke a skill with `/` and its name, or let Claude pick it when the task matches the description.

### Cursor

Project:

```bash
mkdir -p .agents/skills
cp -R skills/seo-aeo-best-practices skills/cold-email-best-practices .agents/skills/
```

User-wide. `~/.agents/skills/` is read by both the Agents window and the terminal UI, and by Codex:

```bash
mkdir -p ~/.agents/skills
cp -R skills/seo-aeo-best-practices skills/cold-email-best-practices ~/.agents/skills/
```

Cursor also reads `.cursor/skills/` and `~/.cursor/skills/`. Type `/` and the skill name to attach it.

## Frontmatter

Both skills use only the two fields the open standard requires:

```yaml
---
name: seo-aeo-best-practices
description: When to use this skill.
---
```

No product-specific commands, hooks, or tool-server names. If your agent can't open a relative file, paste the playbook into the conversation.

## Evidence

Practitioner figures in the playbooks are marked source-claimed. They are directional, not guarantees. Where Google's own documentation disagrees with a practitioner post, the skill follows Google and says so.

## License

MIT. See [LICENSE](LICENSE). Copyright 2026 Jesse Altman.
