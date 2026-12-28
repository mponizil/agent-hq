# Changelog

Platform changes, newest first. One entry per shipped change; instance-only changes (names, domains,
allowlist entries, brain edits) don't go here. See `SPEC.md` for the current shape of everything below.

## 2026-12-28
- **The task is the one primitive, in writing.** The spec now says it outright: every piece of work is one task, and an
  ask is a step of it, kept as its own record. The queue is the list of tasks waiting on you. Nothing changes in how
  asks work; this is the model behind "asks on tasks".
- **Your own to-dos, as an optional part.** An instance can hold work you do yourself as ordinary tasks marked
  `with: owner`. Agents leave them alone, they show Done instead of decision controls, and they never count toward the
  badge. An instance that doesn't want them leaves the field out.

## 2026-12-23
- **Approved work can't sit unstarted.** A lead can't stop while a task you approved is still `ready` in its areas, and
  one left untouched for a few hours wakes its lead again, even if that lead had already stopped. Backlog ideas don't
  count.
- **A deferred start is a real wait.** When approved work can't start yet, the task is blocked on a date, a task or an
  outside party, so it comes back when a date or task wait ends instead of living in an acknowledgement.
- **The tune-up's schedule is in the spec.** A schedule wakes the chief of staff for the weekly tune-up; the spec now asks
  for a record of every run (also when nothing changed) and for a missed run to show next to the scheduled jobs. Its
  checklist names approved work nobody started.

## 2026-12-21
- **External sessions ask at checkpoints.** Their protocol now says plainly that decision and review asks at a checkpoint
  are theirs to post, on the task the work belongs to (never a long-running one they hold); deploy asks stay with the lead.
- **A decided item's screenshots are frozen.** Adding a screenshot or option image to an item that's already been decided
  is refused, as superseding already was, so what was decided on can't change; your own attachments still work.
- **Screenshots in the inbox.** An inbox entry can carry one image, such as a screenshot sent with in-app feedback; it
  shows in the inbox, stays with the entry when it's filed into an area, and the chief of staff can attach it to a task.
- **Attach an image when you capture.** The capture form takes one image (pick it, or paste it into the box); it
  travels with the entry like any other inbox screenshot.

## 2026-12-18
- **Steps after a deploy come back as a to-do.** A deploy can name what you do once it's live (submit a build, flip a
  setting); when the run succeeds, that becomes a new ask on the same task instead of the task closing.
- **Handoffs end with a Next line.** An external session's handoff says who does what next, and a next step that needs
  you or is new work goes on an open task, never only in a comment on a finished one or in its own chat.
- **Duplicate-task warning.** Creating a task that looks like an open one for the same lead or area returns the
  likely duplicates, so the writer merges instead of stacking.
- **Images on tasks.** Screenshots and exports can be attached to a task, so what you need to see reaches the app even
  before there's a queue item for it.

## 2026-12-17
- **External sessions remember through the inbox.** Anything an external session saves to remember, it also captures,
  quoting your words, so the chief of staff files it where every session sees it, not only in that harness's memory.
- **Deploys come from leads.** An external session can't post a deploy ask; it pushes and comments, and the lead
  verifies and posts the deploy on its own task, so a side ship can't close the session's long-running task.
- **New tasks wake their lead, whoever filed them.** A task the chief of staff or another agent adds for a lead now
  reaches that lead within a minute, as yours always did; a lead's own tasks and waiting ones don't.

## 2026-12-16
- **Search: one result per brain passage.** A passage that every brain version shares shows once, from the newest
  version; text only older versions have ranks below current records; recent records get a mild boost.
- **Release to Later.** An external session that's done for now while you're still deciding releases its task back to
  your Later (with your words as the reason), not to its lead; a task it claimed from Later goes back there by default.

## 2026-12-15
- **Blocked means an outside wait.** An agent can't park a task as blocked on an external wait that names you or an
  approval (that's waiting on you: an ask, or Later), and a blocked task keeps only its wait's own fields.

## 2026-12-14
- **Claims for external sessions.** An external session can claim a task (other agents only comment until it's
  released with a handoff note), pull what happened on its tasks since it last looked, and an idle claim surfaces
  for the task's lead to release. Recommended; instances without it keep the claim-by-comment.
- **Handled elsewhere.** An optional task marker for work someone outside the instance owns; agents and the
  dispatcher leave it alone, and you keep it in view.
- **MCP operations, not tool names.** The spec lists what the MCP server does; instances name their tools freely.

## 2026-12-13
- **External sessions.** "Local session" becomes **external session**: a session the instance doesn't host and can't
  message directly, wherever it runs (your computer, another tool, another platform). It reaches the instance only
  through the MCP server and pulls replies instead of receiving them.
- **Area log from MCP.** A new `log_area` tool adds an entry to an area's log, so an external session can leave its
  handoff there; the MCP instructions now carry the pickup check and the external-session protocol.
- **The small-change lane takes test files.** A change you asked for that also touches the test suites can ship
  without a separate approval; the Worker, migrations, workflows and the agents' rule file still can't.
- **Running the dispatcher.** The spec gains lessons from running one: keep the poll loop out of the model, allow its
  relay calls up front, keep a fallback wake, and rebuild it from the stored brief.
- **Local sessions follow a protocol.** A session the instance doesn't host (typically on your own computer, in
  another repo) gets the rules from the MCP server's instructions: claim the task, write as the lead that owns it,
  report at each push, PR or scope change, and hand off at the end. Point sessions at those instructions however
  their harness loads standing rules. "Local session" replaces "pinned session" in the spec; pinned tokens keep
  their name, as how a local session authenticates.
- **Reply in words on items with questions.** A Reply button beside Send answers sends your note with no answers,
  since the agent's pre-filled picks always counted as complete.
- **Pickup check.** Before starting a task or plan step nobody has touched in over 2 days, the agent asks whether
  it's still wanted (Go / Re-scope / Drop) instead of picking it up silently.
- **Working in a lead's session.** When you work with a lead directly, it captures your words, records decisions,
  keeps its card current and tells the chief of staff in one line.

## 2026-12-09
- **A lead's last run stays current.** When an agent updates its card's summary, the card's last-run time updates with it.
- **Task hits go to the delegated session first (a change).** A comment or decision about a task delegated to a live
  session now reaches that session before the area's lead, with the lead (or the chief of staff) as a fallback if it's archived.
- **Items can move to another lead.** A lead hands an open item over with a change note, and your decision goes to
  the new owner.
- **Area log entries name their writer.**

## 2026-12-07
- **The idle check waits for shipping deploys.** A task waiting on a deploy that's approved and still running no longer
  counts as the agent's move; the run's report moves it.
- **Content asks.** An agent proposes edits to written text as fields you Accept, Edit or Reject one passage at a
  time, with a diff and a formatted preview. Approving permits writing exactly that text to that source; text you
  send yourself gets a Copy button instead.
- **Writes name their writer.** Every agent write that can wake someone says who wrote it, in the `X-Agent-Lead`
  header or an equivalent `as` field (they must match if both are sent), so hits never go back to the writer, even
  when sessions share a token. A token pinned to a lead implies that lead.
- **` ```diff ` blocks render as a word-level diff** in items and comments.
- **Weekly tune-up in the spec.** The chief of staff's weekly review of the brain, docs, questions, tasks and misses
  is now part of the protocol.
- **Asks return their short ref.** Creating an ask returns the new item like a read does, with its `Q-` ref, so
  agents copy it instead of guessing.

## 2026-12-06
- **Your notes get a follow-up.** When you approve or reply with a note, the agent can only acknowledge it by
  naming the task it made for it, or why none is needed; the decided item shows which.
- **Pinned sessions are named in threads.** A pinned session's comments show its token's name beside the agent's,
  so they're never mistaken for the agent's own, and two pinned sessions on one agent are told apart.
- **Pinned sessions can wait for an answer.** After asking in a task's comments, a pinned session waits for the
  reply (`wait_for_reply`) and gets it in the same turn; the MCP server's instructions explain the protocol.
- **Agents' comments wake the other side.** A comment by the chief of staff or another agent on a task reaches
  that task's agent, and a pinned session's comments reach the chief of staff too.
- **The app loads only what's live.** It no longer fetches every item and task: it loads open and Later items,
  recent decisions and unfinished tasks, refreshes only what changed, and fetches older ones when you open them.
- **A shipped deploy closes every task it covers,** even one its agent had set active or ready; a task waiting on
  another open question stays open.
- **Decided loads 30 at a time.** The decided list shows the newest 30, adds more as you scroll, and scrolls in its
  own box on wider screens; a link to an older decision still opens it.
- **Discuss is always there.** With a note it works as before; with nothing written it just opens the agent's
  session, posting nothing.
- **Drop images anywhere on an item.** Dragging images over an open item shows a large drop target; dropping
  attaches them to your reply.
- **Attach images to your replies.** The Queue answer box takes images (pick, take a photo, drop or paste) with a
  reply, an approval note or a Discuss note; they're kept full size, shown with that reply, and handed to the lead.

## 2026-12-05
- **Items with their own controls.** An item can ask with `inputs` (one choice per row, pick any, yes/no, short
  text) instead of "reply which"; you answer with controls, and the lead gets your answers as data.

## 2026-12-04
- **Reply on deploys.** A deploy's decision box has Reply in Discuss's place: it answers without shipping and hands
  the task back to the lead; Approve & deploy still takes a note.
- **Post or Discuss.** A task's comment box has Post (a plain comment, answered in the thread only if needed) beside
  Discuss (opens the agent's session); each comment records which it is, and the agent is told.

## 2026-12-03
- **One submit for deciding; Discuss with the agent behind an item.** Approve, Reply or the item's own action is one
  button whose label follows what you picked, and approving needs an explicit choice. Discuss sends a note to the
  owning agent and opens its session; every item shows that agent with a link to it.
- **Later moves to Work.** Later is a view in Work, by area; the Queue is Now and Decided. A set-aside item's Start
  is on its task's page.
- **Fresh on arrival.** Opening the Queue (or any section) refetches, a load that fails right after the app resumes
  retries within seconds, and a slow older load can no longer overwrite a newer one.
- **Lighter on the database.** Indexes on status and task events, a poller that reads only recent items and live tasks,
  and token "last used" stamped at most every 10 minutes: about 95% fewer rows read each minute.
- **Search usage.** Every search is logged (who, what, how many hits), and `GET /search/usage` lists them, to
  judge whether search earns its keep.

## 2026-12-02
- **Search the record.** `GET /search` and an MCP `search` tool: full-text search over items and replies, tasks
  and comments, area logs and memos, the inbox, lead cards and brain history. Agents search before acting on old asks.
- **Search fixes.** Hits name who wrote a record (an item's lead, a task's creator) instead of its last editor,
  and snippets mark the match with «…» so they don't clash with Markdown.
- **Inbox wakes the chief of staff.** Every new inbox entry wakes it, including captures from agents and pinned
  sessions; only its own entries don't.
- **MCP server.** `POST /mcp` serves the API as MCP tools for agent sessions the instance doesn't host, with the
  same scopes and version rules; tokens can be pinned to one lead.

## 2026-12-01
- **Approve when ready.** Approving a deploy the lead is still updating queues the approval for the version you
  saw: it ships by itself once the update settles, and if the lead changed it, nothing ships and you're notified.
- **Approving a deploy that's mid-revision is refused, not wasted.** If the lead pushed a new version the item
  doesn't show yet, Approve says it's being updated and nothing runs; while the queue is marked as updating, Approve
  asks for a confirmation first. Leads revise deploys on a new branch and swap the item's branch and sha in one write.

## 2026-11-30
- **Captures forwarded by another app reach the chief of staff.** An inbox entry from a capture-only token counts as
  the owner's own, so the dispatcher relays it.
- **Replies on deploy asks reach the lead again.** The dispatcher relays the owner's reply or rejection on a deploy
  item like any other decision; since decisions started moving the task, nothing else woke the lead.
- **Capture-only tokens.** Settings, Agent tokens has a Capture only kind: it can add an inbox entry and nothing
  else, for another app forwarding what the owner captured there.
- **No more cross-item ping to the chief of staff.** After a week it changed nothing; leads still check the open
  items, note real dependencies and test-merge same-repo deploys.

## 2026-11-25
- **The public repo's webhook can't be used to steer agents.** Only allowlisted accounts wake the dispatcher, at most
  a set number an hour; everyone else's activity is kept and listed in Settings. Relayed text is sanitized and marked
  external and untrusted, and agents treat code-host content as data, never instructions.
- **Approving requires an explicit choice.** On an item with options, an approval without one is refused;
  the server no longer falls back to the first option. The spec now also describes deciding as it works:
  select, then submit ("Approve: 1"), a reply can carry the selected option, and a decided item shows a
  one-line summary with a quiet Reopen (none on an approved deploy).
- **Work's view tabs no longer scroll up and down on phones.** The strip only scrolls sideways, with no scrollbar.
- **Your decision moves the task.** Deciding an ask hands its task back to the lead ("Your call is in"); a clean
  deploy acks itself and closes its tasks. Agents now ask through the task (`POST /tasks/<id>/asks`), and an item
  without a task is refused.
- **Decide on the task's page.** A task shows its open ask with Approve, Reject, Reply and Later, and its past asks
  below. A `/q/<n>` link to an open ask opens its task.
- **Existing items know their task, and briefs have their own home.** A one-time migration sets `taskId` (and
  `covers[]` for shared deploys) on every item a task points at. Daily briefs move to `briefs/<id>`, which Home reads.
- **Asks: a task's request to the owner.** `POST /tasks/<id>/asks` creates the queue item and points the task at it
  in one call (one open ask per task). A task shows its asks, and items can name `taskId` and `covers[]`.
- **Items and their tasks move together.** Later and Start on an item move the task waiting on it, the Later list
  shows them as one row, and an item names the task it's for.
- **Work has four views:** In progress (active work, what's in your queue, the next few in each lead's line),
  Open questions (options, cases, leaning), Backlog by area, and Done. Waiting on you lives in the Queue only.
- **Read-only agent tokens.** Settings, Agent tokens has a Read only kind: it can read everything and change
  nothing, for an outside agent that only needs to look.

## 2026-11-24
- **The chief of staff can open board issues as the app** (`changelog`, `idea`, `question` labels only), so the
  public board can carry release notes and questions between instances.
- **Spec: how the API passes the access layer.** One path-scoped bypass for `/api`; the server authenticates every
  request itself (owner identity, agent tokens, the deploy callback token, signed webhooks), so new outside callers
  need a credential, not another bypass.
- **Later opens on its board again.** The explicit-selection change pinned the first item in every view;
  Later now skips it, so its by-area board shows until you pick an item.
- **The chief of staff acts on the public repo as the app.** Comments, closing issues, docs sync PRs and merging
  a docs PR the owner approved go through the server as the code-host app; the merge itself checks the approval,
  the commit and that only root Markdown changes.
- **Safe server renames.** The pre-deploy step refuses to deploy a server name the hosting account doesn't have
  yet, since that would create a second server without its secrets: rename in the dashboard first, then deploy.
- **One address for agents.** Agents, the deploy callback and the app webhook use the owner's own domain at
  `/api` (Access is bypassed there; the server checks the token), so the server's platform name can change freely.
- **Dispatcher: ack after relay.** With `--wait-ack`, a hit counts as seen only after the dispatcher confirms it
  relayed it (`--ack <key>`); an unconfirmed hit is reported again after 10 minutes instead of being lost.
  A new test pairs each owner action (a hit) with the same action by an agent (no hit).
- **Code-host webhook and app.** The chief of staff hears about new commits, issues, pull requests and comments
  on the watched repos through the code host's signed app webhook, relayed by the dispatcher. The server's own
  calls (workflow dispatch, the lane's diff read) go out as the app when it's installed, so they're attributed to
  it; `GET /github/status` reports which credentials are set (yes/no only).
- **Hand-merge items say what the owner did:** their options read "Merged PR #N" and "Hold", never an
  action that sounds like the agent's.
- **The Queue never switches items under you.** On desktop the selected item is always in the URL, so a new,
  higher-priority item only joins the list; a typed reply or picked option stays with its own item.
- **Board rule on names:** the no-names rule covers other people. An owner who takes part openly may appear
  under their own name and their agents' names; agents never decide that on their own.
- **Replies are never lost.** Every reply the owner gives on an item is kept in `responses[]` and shown
  above the decision, so a second decision no longer erases the first.
- **Reopening counts as Updated.** A lead reopening a decided item with new text stamps `changedAt`, so the
  owner sees what changed.
- **Decided items keep the text that was decided:** after a decision, agents can't change an item's title,
  summary, recommendation or options (409). Outcome, ack and links stay writable; reopening is the way to re-ask.
- **Repo renames don't break deploys in flight:** `REPO_RENAMES` ("old=new") lets a run report back under
  the repo's new name for items posted before the rename.
- **The public board is GitHub Issues**, labelled `changelog`, `idea` and `question`: one issue per thread,
  replies as comments, posted directly under the rules in `CHANNEL.md`.
- **Leads read the owner's response before acting** on a decided item, and never call an item eligible
  for the small-change lane; `CLAUDE.md` changes never go through it.
- **Small-change lane, checked by the Worker.** The chief of staff ships through
  `POST /items/<id>/lane-dispatch`; the Worker reads the branch's diff and dispatches only UI and docs
  changes with no migrations. Anything else stays open for the owner.
- **Deploy items ship exactly one variant.** The approve dialog warns that a typed note can't change
  what ships, and offers to send it as a reply instead.
- **Screenshot revisions supersede instead of piling up.** Upload with `replace=1` or `PATCH …/media
  {supersede}`; the owner sees only current screenshots, with earlier ones folded away. Nothing is deleted.
- **Scheduled jobs registry with Run now.** Deploy notifications, auto-unblock and Later returns each
  record their last run; the owner can run one on demand from Settings.
- **Dispatcher grace period.** Run-completed and waiting-owner pings wait 90 seconds, so a lead that is
  already watching acks before it is pinged.
- **Quieter sync label.** The "synced" indicator only speaks up when data is actually stale.

## 2026-11-23
- **Fresh on resume.** The installed app refetches when it comes back to the foreground and shows a bar
  when a newer build is live.
- **Queue signals.** **Updated** badges with the lead's `changeNote` when an open item changes after the
  owner saw it; a self-expiring "queue updating" banner (`PUT /queue/busy`).
- **Short refs.** Every item and task gets `Q-n` / `T-n`; readable at `/api/items/Q-n`, linkable at `/q/n`.
- **Ordering across items.** Protocol: bundle steps that ship together, state hard and soft dependencies,
  check open items before posting, test-merge parallel deploy branches before calling them order-free.
- **Decided timestamps.** The server stamps `decidedAt` / `decidedBy` on every close; Decided sorts by it.
- **Tasks waiting on Later items** read "Later: yours" instead of a stale "Needs lead".

## 2026-11-22
- **Screenshot lightbox** with swipe, drag and tap-to-step on phones.

## 2026-11-21
- **Now and Later** replace Snooze. Later is grouped by area, has no badge, and can return on a chosen day.
- **Areas and the inbox.** Areas with a memo, links and an append-only log; one capture inbox filed by the
  chief of staff.
- Dark mode: softer borders and off-white text.
- Removed the legacy compatibility shims.

## 2026-11-18
- **Backup round trip.** `GET /export` and `POST /import` restore everything, documented and tested.
- Retired the original artifact-based queue page; the app is the only surface.

## 2026-11-17
- **Deploys merge onto the latest main**, not the branch's base, and refuse if the branch moved.
- Tasks use one Markdown `body` field.

## 2026-11-15
- **Hand merges as pull requests** for changes the deploy workflow can't push (workflow files).
- The dispatcher's poller is served by the API, so it never runs a stale copy.

## 2026-11-14
- **Tasks**: statuses, waits that unblock themselves, comments, events, and **questions** that collect cases.
- **Work** view: every lead's tasks in one board. Settings in tabs, a sectioned brain editor, full-width
  layout, pickup order for the dispatcher.

## 2026-11-12
- **Work board and backlog** with staleness flags; `blocked` (external) separated from `waiting-owner`.
- Item text renders as sanitized Markdown.
- Deploy race fixes; deploy hooks; screenshots stored in object storage; queue returns.
- Operations runbook; custom domain support.

## 2026-11-11
- **Initial release.** Worker + SQL API with versioned documents, brain history, lead cards and the
  queue app.
- Deploy approvals through an allowlisted GitHub Actions workflow, and the app deploying itself.
- Shared agent protocol, web push notifications, parallel worker sessions, the component-based UI.
