---
name: daily
description: Use when the user types /daily, or starts their working day and wants to go through what waits for them at a client — pull requests built overnight by agents or automation that need their review, approval and merge, and questions or updates addressed to them in Slack, on a task board or on GitHub — "daily start", "morning review", "what's waiting for me", "let's go over the night's PRs".
argument-hint: "[client] [start | next | tabled | status]"
---

# /daily — the morning round, one point at a time

Two parts. **Start**: collect what waits for the user at a client, work out how the points
relate, give one overview. **One by one**: bring up each point, explain it, propose what to do,
and do it when the user says so.

**The rule everything else hangs on: nothing leaves this machine without the user's word for
that one point.** No approval, merge, review comment or message is sent because an earlier
point was approved, because the draft looks obviously fine, or because the user said "love it"
about a draft. The words that act are in `pr` for pull requests and in the table below for messages.

## 0. Before anything

1. Read `~/.claude/skills/daily/clients.md`. It says, per client, where pull requests,
   messages and the board live, and that client's own rules. They override this file.
   - Client named in `$ARGUMENTS`: that one. None named: the client of the current folder, else
     every client in the file.
   - Client not in the file: ask where its pull requests and messages live, add a section, go on.
2. Read `~/.claude/skills/dumbdown/SKILL.md` and `~/.claude/skills/pr/SKILL.md` (every pull
   request point goes through it). Every explanation to the user follows dumbdown's rules at
   the first level (plain words, no acronyms, no analogies).
3. State file: `~/.claude/daily/<client>-<YYYY-MM-DD>.md` (today, `date +%F`).
   - It exists: this is a resume. Read it, re-check each open point is still open, continue
     where it stopped. Do not collect again unless the user says `start`.
   - It does not: the window starts at the `closed:` time of the newest earlier state file for
     this client (no `closed:` there: the end of its `window:`). No earlier file: 72 hours ago.
     A window that is too wide costs little, because answered threads drop out.

## 1. Collect (read only)

Run these at the same time; nothing in this step writes anywhere.

**Pull requests** — every open one in the client's repositories, not only last night's:

```bash
gh search prs --owner <org> --state open --limit 100 \
  --json repository,number,title,author,createdAt,isDraft,url
# then per pull request
gh pr view <n> --repo <org>/<repo> --json title,body,author,state,isDraft,mergeable,\
mergeStateStatus,labels,headRefName,headRefOid,baseRefName,commits,files,additions,\
deletions,statusCheckRollup,reviews,comments
# and the ones merged inside the window, for step 2 (a merged half of a two-part task)
gh search prs --owner <org> --merged --merged-at ">=<window start date>" \
  --json repository,number,title,url
```

Do not read diffs yet. The description and the file list are enough for the overview; the
diff is read at the point's turn, by `pr`.

Drafts are listed in the overview and not brought up as points (a draft is not ready to review).

**Messages** — in the places `clients.md` names, inside the window. A message is a *point*
when the user owes something: a question or request to them, a mention that asks something,
a comment by a person on one of the pull requests, a board card that says it needs a person.
Everything else that is news (taken into work, ready for review, finished) is an *update*: it
goes in the overview and is not a point.

Read whole threads, not single messages, and judge by what is owed, not by who spoke last:

- A question already answered by anyone is not a point.
- A closing word from the other side ("thanks", "got it", "okay") is not a point.
- The user's own "I'll look at it tomorrow" **is** a point: they still owe the answer.

A message that points at something you cannot open (a document behind a login that is not
connected) is still a point. Say in the overview that you could not read it.

**Board** — the cards waiting on a person (stuck, in review), with their task text. A card
that needs the user and has no pull request of its own is counted and shown as a message.

## 2. Relate

For every point, find what it belongs with. Check each of these, do not guess:

| question | how to see it |
|---|---|
| Does this pull request contain another open one? | the other's `headRefOid` is among this one's `commits` |
| Does it carry anything else that is not on main? | its `files` list against the description. The file list decides, not the commit list: merge commits from a shared branch show up as commits and add no files |
| Do two pull requests belong to one task? | same branch name in two repositories (open or merged in the window), or they name each other |
| Which board card is it? | branch name = task name, or the linked issue |
| Which message is about which pull request? | a link, a task name, or the same subject |
| Does a message change what a pull request should be? | a decision or objection newer than the pull request's last commit |
| Does one point block another? | "needs", "waits for", "after ... is merged" in the body or card |

Then order the points:

1. A pull request contained in another comes before the one containing it.
2. A message that could change a verdict comes before that pull request.
3. A message that is only about a pull request is shown with it, right after it.
4. Otherwise: smallest and least risky first, so the count moves.

## 3. Overview

Write the state file, then show one overview, short enough to read in a minute:

```markdown
# <Client> — <date>, since <window start>

**Waiting for you:** <N> pull requests, <M> messages.

**Pull requests**
1. [<title>](<url>) — <one plain sentence: what it does> · <lines added>, <files> · checks <green/red/running>
   <only if true: "contains number 2" / "answers Reut's question" / "marked severe">

**Messages**
1. <who>, <where>: <one plain sentence: what they ask> — [link](<url>)

**For information** (nothing to do): <updates, drafts, cards that moved — two lines at most>

**How they connect:** <two or three sentences: what depends on what, and the order I suggest>
```

Every pull request, issue and message is a clickable link. Then go straight to the first
point; do not wait to be asked.

## 4. One by one

**Before every point, first line, always:**

```
prs: <done>/<total> · msgs: <done>/<total>
```

Done = approved and merged, rejected, sent, or skipped. A tabled point is not done; while any
are tabled add ` · tabled: <n>`. Update the state file after every point.

### A pull request

Follow `~/.claude/skills/pr/SKILL.md`, all of it, for this one pull request. Hand it:

- the count line, which goes on top of what it shows;
- what step 2 found: pull requests inside this one, its twin in another repository, its board
  card, and the messages about it (each with its link), so it does not search for them again;
- that a `table` comes back here.

Then record its outcome in the state file: `merged`, `approved-not-merged`, `rejected`,
`tabled`, or `open` when the user moved on without a word. After a merge, the pull requests
that contained this one have changed: `pr` looks at them again when their turn comes.

### A message

Research before drafting: the whole thread, the pull request, task or code it is about, and
what was decided before (earlier threads, the task text). Then show:

````markdown
prs: 4/4 · msgs: 1/3

## <who>, <where> — [open](<url>)

**They ask** — <plain words>

**What I found** — <the facts the answer rests on, each with its link; say what you could not find>

**Suggested reply**

```
<the message, in the user's voice>
```

send · edit · table · skip
````

The reply sounds like the user: short, direct, the language of the thread. To a non-technical
person, follow section 3 of `~/.claude/skills/tell-client/SKILL.md`. Never promise a date, a
price or a piece of work the user has not agreed to: leave that as a question to the user
above the draft. The reply states the answer, not how it was found: never "I went through the
code", "I read the whole thread", "I checked" — the assistant did that, not the user.

| the user says | do |
|---|---|
| `send` | send it where the question was asked, in the same thread; confirm with the link |
| `edit` + what | change the draft, show it, wait |
| `table` | mark tabled, next point |
| `skip` | no reply needed; mark done, next point |

## 5. Tabled, then close

When every point has had its turn, bring the tabled ones up again, in the order they were
tabled, each shown in full again with its `(tabled)` mark and re-checked first. `table` a
second time leaves it for tomorrow: it stays in the state file and is the first thing in the
next day's overview.

Close with a few lines: merged (links), rejected (links), sent (links), left for tomorrow, and
anything now waiting on a person other than the user. Write the closing time into the state
file; the next run's window starts there.

## State file

```markdown
# <client> <date>
window: <start> .. <collected at>
closed: <time, when the round ends>

| # | kind | what | link | state | goes with | note |
|---|------|------|------|-------|-----------|------|
| 1 | pr   | Zero data retention | <url> | merged | inside 2 | approved 09:14 |
| 2 | pr   | Read-only sending list | <url> | tabled | contains 1 | waits for a signature decision |
| 3 | msg  | Reut, direct message | <url> | sent | about 2 | |

for information: <the overview's updates, as links>
```

Rows are in the order of step 2, so a resume continues down the table without working the
order out again.

States: `open`, `merged`, `approved-not-merged`, `rejected`, `sent`, `skipped`, `tabled`,
`tomorrow`. Who and where plus the link, never the text or subject of a message or anything a
client wrote.

## Mistakes to avoid

- Counting updates as points, so the total is inflated and the round never ends.
- Posting because the user reacted warmly to a draft. Only the words in the tables send.
- Moving a board card or running a board command to tidy up. Some post to a channel
  (`clients.md` says which); tell the user and let them decide.
- Merging a containing pull request before the one inside it, without saying both go in.
- Reviewing a pull request by memory of this file instead of reading `pr`: its rules for the
  diff, the comment and the words that act are the only ones.
