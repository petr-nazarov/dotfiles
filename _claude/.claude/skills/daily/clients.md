# Clients for /daily

One section per client. A client's rules here override the skill's defaults.

## tetrisponse

Folder: `/workspaces/repos` (devcontainer), or a `tetrisponse` folder under `clients`.

**The user**: Petr. GitHub login `petr-tetrisponse`, Slack id `U0BL9JWU5N2`.

**Pull requests**
- GitHub organization `Sabres-AI`, every repository. The night builder opens them as
  `tetris-agent-bot`; people's pull requests are points too.
- Skip pull requests in `dev-agent` that only change `tasks/*.md`: a workflow merges those.
- Merge with a merge commit (`gh pr merge --merge`). Never squash: the night's branches are
  merged into each other through a run branch (`run/<date>`), and a squash makes the later
  ones conflict.
- A run branch is never a pull request and is never merged by hand.
- The main branch needs a pull request and no approvals. The approval is a record that Petr
  looked, not a gate.
- Pull request descriptions have fixed sections worth reading first: "Decided without asking",
  "Needs Reut", "Needs a person or an outside party", "Builds on", and a security verdict line
  at the bottom. "Builds on: nothing unmerged" has been wrong before; check the file list.
- The label `security-severe` is the risk mark. The builder pauses while three open pull
  requests carry it, so each one merged or rejected lets it take the next task. When it is
  paused, say so (in daily's "How they connect"; in `pr`, under the risk label).

**Messages**
- Slack `#dev-agent` (`C0CQRS85UQY`): the builder posts "taken into work", "ready for review"
  and "stuck" here. These are updates, except "stuck", which is a point when it needs Petr.
  "Paused: ..." posts and Reut's automated "Sabras ops card" are updates too; the card's
  recommendations go into the overview.
- Slack `#the-sabreses-team` (`C0BLJBFF0A2`, private): the team's channel.
- Slack direct messages with Reut (`D0BL9JXL7TQ`): read the channel inside the window.
- Other direct messages and mentions: search `to:<@U0BL9JWU5N2> after:<day before the window>`
  with channel types `im,mpim`, and `<@U0BL9JWU5N2>` in the channels. 20 results a page,
  dates by day only.
- A Slack link is `https://tetrisponseworkspace.slack.com/archives/<channel id>/p<timestamp without the dot>`.
- People's comments and reviews on the pull requests above, and on issues in
  `Sabres-AI/dev-agent`:
  `gh api "repos/Sabres-AI/dev-agent/issues/comments?since=<window start, ISO>"`, the bot's left out.

**Board**
- GitHub project "Dev agent tasks". The full list is over a megabyte (every card carries its
  task text), so always filter:
  `gh project item-list 3 --owner Sabres-AI --format json --limit 300 --jq '.items[] | select(.status=="Stuck" or .status=="In review")'`
  Columns: Backlog, Todo, In progress, Stuck, In review, Done, Won't do.
- "In review" cards are the tasks whose pull requests wait for Petr. "Stuck" cards say what
  they wait for in the task text.
- Task name = branch name = file in `dev-agent/tasks/<column>/`.

**Rules**
- Board commands in `/workspaces/repos/dev-agent` (`just task start`, `just task add-pr`,
  `just task move <task> stuck`) post to `#dev-agent` as the Dev agent app. Never run one
  during the round without telling Petr first that it will post.
- After a reject, the builder reworks the same pull request only when its task is moved back
  to Todo. Offer that, do not do it: Petr moves Sabras tasks (`feat-sabras-*`) to Todo himself
  in the evening.
- Every pull request and issue named to Petr is a clickable link.
- Go easy on the laptop: do not clone repositories or run test suites to review. Read through
  `gh`.
