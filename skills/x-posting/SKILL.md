---
name: x-posting
description: Draft, approve, schedule, publish and log posts on the user's X (Twitter) account about AI-agent and MCP security. Use when the user asks to post, draft, schedule or review an X or Twitter post, to check today's drafts or scheduled posts, to log a published post, or mentions the daily X research job — even if they don't name the skill. Never posts text the user has not approved. Not for other platforms.
---

# X posting workflow

An account is a reputation: a wrong claim or a post the owner never saw costs
more than a missed day. So this workflow puts a human approval and a primary
source in front of every post.

## Files (defaults — use the paths the user's rules name)

- `~/agent/x/drafts/YYYY-MM-DD.md` — written by the daily research job. Drafts only.
- `~/agent/x/RESEARCH.md` — verified facts with source URLs, dated sections.
- `~/agent/x/POSTS.md` — log of everything published: a table with
  `Date | Type | Text (short) | Link / target | Stats`, newest at the bottom.
  Types seen: original, reply, quote, repost, follows, profile, deleted.
- `~/agent/x/scheduled-YYYY-MM-DD.md` — approved posts with times. Each entry is
  `## N — ~HH:MM`, `Text:`, `Reply:` (sources) and a `Status:` line (`pending`,
  then `[posted <url>]`). Its header records when and how the user approved.
- `~/agent/x/PLAYBOOK.md` — strategy notes, if present; read it before drafting.
- The change log (`~/AGENT_LOG.md`, see `agent-log`).

## Rules

1. **The user approves the exact text** of every post, in the conversation, before
   it goes out. A summary or "post something about X" is not approval. If the text
   changes by one word, ask again. Without approval, write a draft and stop. The same
   goes for every other action on the account: replies, quotes, reposts, follows,
   deletions and profile edits each need the user's approval of that exact action.
   In a non-interactive (headless) session nobody can approve, so never post there;
   draft only.
2. **Verify every claim against a primary source** (advisory, spec, paper, vendor
   bulletin) fetched now. Record it in `RESEARCH.md` with the URL. Unverifiable
   claims do not get posted.
3. **Sources go in a self-reply**, not the main post (keeps the main post free of links). Reply text is part of what the user approves.
4. **Voice:** proper capitalisation, human, light wit, plain words. No AI-sounding
   phrasing (no "delve", "game-changer", rhetorical-question openers, em-dash chains,
   emoji clusters), no hashtag spam. Short enough to read in one breath. Say what a
   thing does, then the lesson.
5. **No secrets or private data** in posts, drafts or logs.

## Workflow

1. Read today's draft file and the tail of `POSTS.md` (avoid repeats). Read the tail
   of the change log for open items.
2. Pick or write candidates; check each claim; show the user the exact post and reply text.
3. On approval, write `scheduled-YYYY-MM-DD.md` with `Status: pending` for each.
4. **Post** with the Chrome browser tools (load the `claude-in-chrome` skill first):
   compose the original, compare the composed text with the approved text exactly
   (autocomplete and link cards can alter it), post, open it, post the sources
   self-reply, copy the post URL.
5. **Log** right after: set the entry's `Status: [posted <url>]`, append a row to
   `POSTS.md`, append an entry to the change log.
6. **Scheduling:** one-shot cron jobs (`CronCreate`) live only in the current session
   and vanish on clear or exit. The `Status:` lines in the scheduled file are the
   source of truth. A fresh session may resume a `pending` entry only if its
   approval header covers it and it is less than a few hours late; otherwise, or if
   in doubt, re-show the exact text and ask again before posting.
7. **Failures:** if X asks for login, a CAPTCHA or verification, or posting fails
   twice, stop and tell the user what you saw. Don't retry in a loop, don't try
   another account, don't work around a login.

## Example scheduled entry

```
## 1 — ~13:30
Text: <approved post text>
Reply: Advisory: https://github.com/advisories/GHSA-xxxx-xxxx-xxxx
Status: pending
```

After posting: `Status: [posted https://x.com/<handle>/status/<id>]`.

## Guardrails

- Never post, reply, follow, delete or repost without the user's approval of that exact action.
- Never invent a source, number or quote; mark anything unverified as such and leave it out.
- Never claim a post is live without having seen it on the page.
- Never log a post that did not go out; log deletions as their own row.
