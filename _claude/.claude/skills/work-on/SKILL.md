---
name: work-on
description: Use when the user types /work-on, or wants to take one task into work without blocking the conversation they are in — "take this into work", "I'll work on this one separately", "spin this off", "open a session for this task" — and when /daily's `take` or a sent reply that promises work calls it. Writes the task down as the user's own commitment, with a task.md, and starts a named background Claude session for it that the user opens in their own tmux pane.
argument-hint: "<what the task is> | promise <what was promised> | list"
---

# /work-on — take one task into work, in its own session

The user works through many things at once. When one of them will take a while, they take it
into work: it becomes **their own commitment** (not a card on the client's board), gets a
`task.md` that says everything about it, and gets **its own Claude session**, started in the
background with a name the user can find. The conversation they were in (often `/daily`)
carries on.

Two parts: **Start** (in the conversation the task came from) and **In the task session**
(what the new session does). The new session is told to read the second part.

**Never touch tmux.** Do not open windows, panes or sessions, and do not send keys. Start the
Claude session in the background and give the user its name; they open it themselves.

**Nothing leaves this machine without the user's word**, the same rule as `/daily`: a reply
that says "I'm on it" is a draft until the user says `send`.

## Where things live

| where the session runs | folder |
|---|---|
| a devcontainer (`/.dockerenv` exists) | `~/.claude/work/<client>/` — the container's home is kept across restarts |
| this machine | `~/Sync/Work/<client>/` — synced to the user's other devices |

In that folder:

- `commitments.md` — every commitment for this client, carried over from day to day.
- `<task>/task.md` — one folder per task; notes and files worth sharing go next to it.

**Client**: the one named by the caller (`/daily` passes it). Otherwise the client whose
`Folder:` in `~/.claude/skills/daily/clients.md` matches the current folder. Otherwise the
name of the current repository's folder.

**Task name** (`<task>`): short kebab-case, at most 30 characters, plain letters, digits and
dashes. Use the name the task already has when it has one: the branch, the board card, the
task file. Otherwise make one from what it is about: `reut-export-question`,
`sabras-signature`. The caller may pass the name of a task already on the list: then it is
that task. A `<task>/` folder that already exists is the same task when its `task.md` has the
same `promised to` link, or the caller said so: update it (see *A promise only*). Otherwise it
is another task: add `-2`. Unsure: ask the user.

**Session name**: `<client>-<task>`, for example `tetrisponse-sabras-signature`. It is shown in
the prompt box and the terminal title, and it is what `claude attach` takes.

## Start

`$ARGUMENTS` is what the task is. With `promise`, see *A promise only* below. With `list`,
see *List*.

### 1. Gather

From the conversation so far, and only from it (do not research again what was already read):

- What the task is and what "done" means, in plain words.
- Who asked and where, with the link. Nobody asked: it is the user's own task.
- What the user already promised them, word for word if it was sent.
- The facts already found, each with its link: the thread, the pull request, the card, the
  files, what was decided before.
- Where the work happens: the folder or repository to start in (inside a devcontainer,
  under `/workspaces/...`).

Anything that is unclear and would change what gets done: ask the user now, in one message,
before writing anything. Otherwise do not ask.

### 2. Write task.md

`<folder>/<task>/task.md`:

```markdown
# <task title in plain words>

client: <client>
session: <client>-<task>
state: open
promised to: <who, where> — <link>        (or: nobody, own task)
by: <YYYY-MM-DD>
taken: <YYYY-MM-DD HH:MM>
updated: <YYYY-MM-DD HH:MM>
work in: <folder to start in>

## The task
<what it is and what done means, a few lines>

## Where it came from
<summary of the conversation it was taken from: what was asked, what was found, what was
decided and why, what was left open. Ten to twenty lines. Only what this task needs; the
rest of that conversation stays out.>

## Already found
- <fact> — <link>

## Plan
(the task session writes this)

## Done

## Left

## Notes
```

`by` is today unless the user or the promise says otherwise. "Today", "this evening" and "end
of day" are today; "tomorrow" is tomorrow's date.

What a client wrote goes in as a short summary with its link, never pasted whole.

### 3. Record the commitment

Add a row to `<folder>/commitments.md`, creating it if needed:

```markdown
# Commitments — <client>

| task | promised to | by | state | session | taken |
|------|-------------|----|-------|---------|-------|
| [sabras-signature](sabras-signature/task.md) | Reut, Slack DM — <link> | 2026-12-16 | open | tetrisponse-sabras-signature | 2026-12-16 10:42 |
```

The row's `session` is `none` until step 4 starts one. `/work-on` adds rows and fills in
`session`; `/daily` updates their `state` from each `task.md`. A task session
never writes this file; it writes only its own `task.md`. Several task sessions run at the
same time, and that way none of them overwrites another's change.

### 4. Start the session

From the folder in `work in:`:

```bash
cd <work in> && claude --bg -n <client>-<task> --dangerously-skip-permissions \
  "Read ~/.claude/skills/work-on/SKILL.md, section 'In the task session', then <folder>/<task>/task.md, and do what that section says. Write the plan into task.md, reply with it and stop: change nothing outside task.md until the user says go."
```

Use the real, absolute path of `task.md` in that prompt (`~` and `$HOME` are fine).

`claude --bg` prints a short id. Write it into `task.md` under `session:` as
`<client>-<task> (id <id>)`, set `state: starting`, and put the session name in the
commitment's row.

If `claude --bg` fails or is not available, start nothing else and leave `state: open`.
Print the line for the user to run in a pane of their choosing instead:

```bash
cd <work in> && clauded -n <client>-<task> "Read ~/.claude/skills/work-on/SKILL.md, section 'In the task session', then <folder>/<task>/task.md, and do what that section says. Write the plan into task.md, reply with it and stop: change nothing outside task.md until the user says go."
```

### 5. Tell the user

Short, with the name to jump to on a line of its own:

````markdown
Taken into work: <task title> — promised to <who> by <date>.

```
claude attach <client>-<task>
```

It has read task.md and will wait for you with a short plan. Notes: <folder>/<task>/
````

Inside a devcontainer, add that the pane must be in the same container (`devshell` first).

If someone asked for this and has not been told yet, draft the reply: one or two lines, in
the user's voice and the thread's language, saying they are on it and when to expect it. It
promises only what the user agreed to: no date they did not give, no scope they did not
accept. Show it with `send · edit · skip`, and send it, in the same thread, only on `send`.
Called from `/daily`, hand the draft back to daily instead; daily shows it.

Then go back to what the user was doing. Called from `/daily`, return the task name, the
session name and the draft reply, if any.

### A promise only

`/work-on promise <what>`: the user promised something that needs no session of its own yet
(an answer by tomorrow, a look at something later). Do steps 1 to 3 with `state: open` and
`session: none`, skip step 4, and say in one line that it is on the list. `/daily` calls
this after a reply it sent promises work. When the user later wants a session for it,
`/work-on <task>` with the same task name starts one from the existing `task.md`: step 2
updates the file instead of writing it again, and step 3 updates that row's `session` instead
of adding a row.

### List

`/work-on list`: show `commitments.md` for the client with each `state` and `updated` read
fresh from its `task.md`. Mark a commitment past its `by` date that is not `done` or
`dropped` as **late**. Give each open one its `claude attach <session>` line; one with
`session: none` gets "no session yet — `/work-on <task>` starts one" instead.

## In the task session

You were started by `/work-on` for one task. Your instructions are its `task.md`.

1. **Read `task.md`** and the links in *Already found* that you need. Do not research again
   what *Where it came from* already settles.
2. **Write a short plan** into `task.md` under *Plan* (at most ten lines) and set
   `state: waiting`, with `updated:` set to now.
3. **Reply with the plan and stop.** Say in one line what you need from the user, if
   anything. Do not start the work: the user attaches to this session and says when.
4. When the user says go, set `state: working` and do the task with them. Keep `task.md`
   current, so `/daily` and the user can see how it goes without opening this session:
   - after each real step: a line under *Done*, what remains under *Left*, `updated:` now;
   - decisions and why, and anything worth sharing, under *Notes*;
   - waiting on a person or a thing outside: `state: waiting`, and under *Left* who or what,
     with the link.
5. **Finished**: `state: done`, *Done* says what was delivered, with links (pull request,
   commit, message). If the promise was to someone, draft the message that tells them, and
   send it only on the user's `send`.
6. **Dropped** (the user decides not to do it): `state: dropped` and one line why under
   *Notes*.

States: `open` (on the list, no session: a promise only, or `claude --bg` failed),
`starting` (session started, no plan yet), `waiting` (plan given and waiting for the user's go,
or blocked on someone), `working`, `done`, `dropped`.

Write only this task's `task.md` and files in its folder. Never `commitments.md`, never
another task's folder.

## Mistakes to avoid

- Opening a tmux window or pane, or sending keys to one. The user does that.
- Starting the work in the background before the user has attached and said go. The session
  runs without permission prompts, so the prompt and this section are the only brake: change
  nothing but `task.md` before the go.
- A session name the user cannot type: spaces, capitals, punctuation other than dashes.
- Copying the whole source conversation into `task.md`. A summary, plus links.
- Sending the "I'm on it" reply because the user liked the draft. Only `send` sends.
- Writing `commitments.md` from a task session, so two sessions overwrite each other.
