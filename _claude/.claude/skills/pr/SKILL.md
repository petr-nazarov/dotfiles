---
name: pr
description: Use when the user types /pr, or gives a pull request (a link, `repo#123`, or a number in the current repository) and wants it reviewed, explained in plain words, approved and merged, or rejected with a comment — "look at this PR", "review and merge 35", "can I approve this?". Also used by /daily for every pull request point.
argument-hint: "<pull request link | owner/repo#n | n>"
---

# /pr — one pull request: explain, suggest, act on the user's word

Look at one pull request, read what it really changes, explain it plainly, draft an approve or
reject comment, and do it when the user says so.

**The rule everything else hangs on: nothing leaves this machine without the user's word for
this pull request.** No approval, merge or review comment is posted because the draft looks
obviously fine, because the user said "love it" about a draft, or because they approved another
pull request. The words that act are in the table in step 5.

## 0. Before anything

1. **Which pull request.** A link, `owner/repo#n`, or a bare number in the current folder's
   repository (`gh repo view --json nameWithOwner`). Nothing given: ask for it. Several given:
   one after another, each through all steps, each needing its own word.
2. **Client rules.** Read `~/.claude/skills/daily/clients.md` and take the section whose GitHub
   organization owns this repository. Its rules (merge method, description sections to read
   first, risk label, what not to run) override this file. No section matches: the defaults
   here, and merge with the method the repository's recent merges on its main branch used.
   The file is missing: say so in one line (this machine has no client rules), then go on with
   the defaults. A client note meant for daily's "How they connect" goes under *Its own risk
   label* here.
3. Read `~/.claude/skills/dumbdown/SKILL.md`. *What and why* and *What to note* follow its
   rules at the first level (plain words, no acronyms, no analogies). Names stay as written and
   need no explaining away: pull request titles and numbers, labels, links, and in the comment
   the names things have in the code.
4. Who acts: `gh api user --jq .login`. Same as the author: see step 5.

**Called from /daily**, daily hands over: the count line, what its step 2 found (pull requests
inside this one, messages about it), and the state file to update. Use those; do not search
again for what daily already found. Standalone, find them yourself in step 1.

## 1. Look (read only)

Always fresh, even if seen earlier in the session — earlier merges may have merged into it,
conflicted with it or changed its checks:

```bash
gh pr view <n> --repo <owner>/<repo> --json title,body,author,state,isDraft,mergeable,\
mergeStateStatus,labels,headRefName,headRefOid,baseRefName,commits,files,additions,\
deletions,statusCheckRollup,reviews,comments,url
```

Already merged or closed: say so with the link, stop. A draft: say it is a draft and ask
whether to review it anyway.

Standalone, also check, do not guess:

| question | how to see it |
|---|---|
| Does it contain another open pull request? | `gh pr list --repo <owner>/<repo> --state open --json number,title,headRefOid,url`: another's `headRefOid` among this one's `commits` |
| Is it inside another open pull request? | the same list: this one's `headRefOid` among another's `commits` (`gh pr view <m> --json commits`) |
| Does it carry anything else not on the base? | its `files` against the description. The file list decides: merge commits from a shared branch show up as commits and add no files |
| Is there a twin in another repository? | `gh search prs --owner <owner> --head <headRefName> --json repository,number,state,url` |
| What do people say about it? | `comments` and `reviews` from people (bots left out) |

## 2. Read the diff

`gh pr diff <n> --repo <owner>/<repo>`. Source before tests before documents. When it contains
another open pull request, read only its own part:
`gh api repos/<owner>/<repo>/compare/<inner headRefOid>...<this headRefOid>`. Too large to read
whole (over about 1500 lines of its own part): read all of its source and the tests by name,
and name what was left unread in *What to note*'s last line.

Do not clone or check out the branch or run its tests to review; read through `gh`.

## 3. Show

````markdown
<count line, only when called from /daily>

## [<title>](<url>) — <owner>/<repo>

**What and why** — <the problem, what the change does, what it leaves alone>

**What to note**
- <only what is true here, checked against the diff, not copied from the description>

**I suggest: approve** (or **reject**) — <one sentence why>

```
<the comment, written to go under the user's name>
```

approve · reject · edit · table · take
````

*What to note* is checked, in this order; leave a line out when there is nothing to say:

- **The description against the diff.** Files or behaviour the description does not mention,
  claims the diff does not bear out. Say it plainly when the description is wrong.
- **Other pull requests inside it**, and what merging this one therefore also merges.
- **Choices the builder made without asking**, and whether each is the stricter or looser option.
- **What it needs from a person** after merging (a signature, a setting, a decision).
- **Checks**: green, red or still running; failing tests named, with the stated reason.
- **Its own risk label**, if it has one.
- **What people said about it**: comments, reviews, and the messages daily handed over.
- **Not read:** <the files or parts left unread, by name> — only when something was left
  unread; nothing else in the review says how it was read.

Each line is a fact about the pull request ("the description says it builds on nothing
unmerged; it carries all of #34"), never about the review itself. Wording such as "I read the
whole diff", "I went through the code", "I checked every file", "after reviewing" has no place
anywhere in what is shown or posted.

Pull request titles stay as written. Every pull request named is a clickable link.

## 4. Verdict and comment

Suggest **reject** when checks are red for a reason the change caused, the diff does something
the description hides, it contradicts a decision in a newer message or comment, or it needs a
decision the user has not made. Otherwise **approve**. Say when you are unsure and why.

It contains an open pull request the user has not decided on: the verdict is about this one's
own part, and the suggestion says so — **I suggest: approve, after [#<inner>](<url>)** — and
the choice line gets ` · #<inner> first` (that word runs this skill on the inner one, then
comes back to this one). A description that hid the inner one is a note, not by itself a
reason to reject.

The comment is read by the team on GitHub, so it may name a thing by its name in the code.
Short, plain, first person. For approve: what is being approved in a sentence or two, then notes
for whoever reads it later. For reject: what has to change before it can be merged, specific
enough to act on with nothing but the comment.

The comment goes out under the user's name, so it holds only two kinds of sentence: what the
change does or what has to change, and notes for later readers. Never "I read the whole diff",
"I went through the code", "I reviewed every file", "I checked", "I tested" or the like: the
assistant read the diff, the user did not, and no sentence says how it was read.

After showing it, name any sentence that commits the user to something they have not seen or
decided ("this also approves number 34, which you have not looked at yet").

## 5. The user's word

| the user says | do |
|---|---|
| `approve`, nothing undecided inside it | post the approval with the comment, merge, confirm it merged |
| `approve`, it contains an open pull request the user has not decided on | post nothing yet. Say in one line that merging also puts [#<inner>](<url>) into main with no review of its own, and show the choice line as `approve both · #<inner> first · reject · edit · table · take` |
| `approve both` | post the approval with the comment, merge, confirm it merged |
| `reject` | post the comment as a request for changes; do not close |
| the opposite of what was drafted | draft that comment, show it, wait for the word again |
| `edit` + what | change the draft, show it, wait |
| `#<inner> first` | this skill on the inner one, from step 1; then this one again, looked at fresh |
| `table` | do nothing on GitHub. From /daily: mark tabled, back to daily. Standalone: stop |
| `take` | do nothing on GitHub. From /daily: back to daily, which takes it into work. Standalone: run `~/.claude/skills/work-on/SKILL.md` for it, handing it what this review found |
| a question | answer it, show the choice line again |

Anything else — "looks good", "love it", "ok", "ship it", "merge it", "go", "lgtm", "yes",
a thumbs up — is not a word that acts: say nothing was done yet and show the last choice line
again.

The comment goes in on standard input, so it works wherever `gh` runs (also through
`docker exec -i`):

```bash
gh pr review <n> --repo <owner>/<repo> --approve --body-file - <<'EOF'
<the comment>
EOF
gh pr merge  <n> --repo <owner>/<repo> --merge     # or the method clients.md gives
gh pr view   <n> --repo <owner>/<repo> --json state,mergedAt,url

gh pr review <n> --repo <owner>/<repo> --request-changes --body-file - <<'EOF'
<the comment>
EOF
```

- Re-run step 1's `gh pr view` right before acting. New commits since the draft: show what
  changed and wait for the word again.
- Merge refused (red checks, a conflict, a rule): say what GitHub answered and stop there. It
  is "approved, not merged". Never `--admin`, never a forced merge, never `--auto`, even though
  the user's account could.
- The user is the author: GitHub refuses the approval (and the request for changes). Post the
  comment as a plain comment (`gh pr comment`), merge on approve, and say that is what happened.
- After a merge, look at every pull request that was inside this one
  (`gh pr view <inner> --json state,mergedAt,url`). GitHub marks it merged: say so with its
  link, and that it went in with no review of its own. Still open (a squash or rebase merge
  does that): say its changes are in main anyway and it is left open, for the user to close. Called from /daily, hand its new state
  back too, so its row in the state file reads `merged` with the note "inside #<n>".
- After a merge, pull requests that contained this one have changed: say which.

Close with one line: what was done, with the link (merged / approved, not merged / changes
requested / left as it was).

## Mistakes to avoid

- Explaining a pull request from its description. The description is the builder's claim; the
  diff is what gets merged.
- Posting because the user reacted warmly to a draft. Only the words in the table act.
- Merging a pull request that contains another without saying both go in.
- Reusing a `gh pr view` from earlier in the session instead of looking again.
- Narrating the review ("I read the whole diff", "I went through the code") in what is shown
  or posted. Only *Not read* speaks about reading, and only to name what was skipped.
