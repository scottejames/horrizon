# TODO

Backlog for Horizon. `Up next` and `Later` are product/UX; `Infrastructure`
is technical debt or platform limitations. When something ships, move it
into `Shipped` (checked) rather than deleting the line — see
`.claude/skills/update-project-artifacts/SKILL.md`.

## Up next

Raised reviewing a real screenshot of the Areas of Responsibility tree
(2026-07-30):

- [x] ~~Confirm the sidebar heading no longer wraps~~ — verified with a
      real Playwright screenshot on 2026-07-30: fits on one line at 270px.
- [x] ~~Persist each Area's collapsed/expanded state across sessions~~ —
      see Shipped.
- [x] ~~Sort and filter tasks within a horizon list~~ — see Shipped.
- [x] ~~Edit a task's priority after it's created~~ — see Shipped.
- [x] ~~Rapid multi-task capture scoped to a project~~ — see Shipped.
- [ ] **A real review mechanism, so tasks — Someday ones especially — don't
      get silently forgotten.** Right now nothing ever prompts you to
      revisit a Someday task; it just sits there indefinitely unless you
      happen to open that tab yourself. **Explicitly not a priority right
      now.** Related to the "Scheduled review cadence per Area/Project"
      idea below (OmniFocus's per-project review interval) — when this
      gets picked up, decide whether it's that general mechanism or
      something Someday-specific, rather than building both separately.
      Also related to the completed-task purge/narrative feature (see
      Shipped): that one already solves "don't lose the record of what
      happened" for *done* tasks — this one is the mirror problem for
      tasks that never got scheduled at all.
      Raised 2026-07-31.
      - The sidebar's "N in Someday" indicator (2026-07-31) currently uses
        the simplest possible stand-in rule for "needs review": it shows
        whenever there's at least one Someday task, with no concept of how
        long it's been sitting there or whether it's already been looked
        at. That rule is a placeholder, not a considered design — revisit
        it together with the real review mechanism above, not in
        isolation.

- [x] ~~**Automatic day rollover.**~~ **Rejected 2026-10-08.** Today and
      Tomorrow are buckets meaning "now" and "next", not calendar days, and
      moving work between them is a manual decision based on intent (see
      design-principles.md's "Plan vs Do"). Moving tasks because the date
      changed would contradict that. Don't reopen without revisiting that
      principle first.

- [ ] **Task notes: progress log, checklist, promote to project.** Lets a
      task hold notes so progress can be recorded and the task broken down
      as needed. Agreed design (2026-10-08), to be built in this order:
      1. ~~**Progress log.**~~ Shipped 2026-10-08 (see CHANGELOG). Dated entries that are only ever added to (e.g.
         "8 Oct: emailed supplier, waiting on quote"), never edited in
         place. Stored as a `notes: a.json()` array of `{ at, text }` on
         `Task` itself. Not a separate `TaskNote` model, because that
         would need its own cascade-delete/purge logic and would add
         another way for writes to race (see design-principles.md's
         narrative race notes). A task drawer modelled on `ProjectDrawer`
         opens from a task and shows the log plus an "add progress note"
         input. `TaskRow` gets a small indicator (e.g. a note count or
         `2/5`) so tasks with detail stand out in the list.
      2. ~~**Checklist.**~~ Shipped 2026-10-08 as a free-text **breakdown**
         instead (see CHANGELOG): a structured checklist was dropped in
         favour of free text you can shape however you like. Do-window
         tasks only, same rule as notes.
      3. **Promote to project.** Once a step needs its own schedule, it's a
         real task, and Horizon already groups tasks with Projects. Don't
         add `parentTaskId` subtasks, which would duplicate Projects. Instead,
         a "Promote to project" action creates a Project from the task and
         copies the progress log into the project's narrative. The
         breakdown is free text now, so it can't be turned into tasks
         automatically: decide whether to offer "one task per line" (with a
         chance to edit first) or just carry the text across as the
         project's description.
      **Purge interaction:** a task's notes and breakdown are deleted along with the
      task when the 24h purge runs. That loss is accepted for now and is
      resolved by the archive item below, not by special-casing notes.
- [ ] **Archive completed tasks instead of deleting them at 24h.** Today a
      done task is deleted 24h after completion. Change this so that at 24h
      it's *archived* (hidden from the horizon lists but still stored and
      viewable), then actually deleted about a week later. This leaves
      time to capture anything worth keeping, especially task notes (see
      above), before it's gone. Open questions: exact retention period
      (~7 days), where archived tasks are viewed (per project? a global
      Archive view?), whether the narrative fold-in happens at archive time
      or at deletion, and whether a task can be un-archived. Touches
      `useNarrativeMaintenance` / `src/lib/narrative.ts` and the
      design-principles.md "Completed tasks fade into a project's
      narrative" entry. Same client-side-timer limitation applies.
      Raised 2026-10-08; not started.

- [ ] **Phone layout: header overlaps itself and the page scrolls
      sideways.** At 390px the Personal/Work toggle, date, Help and Sign out
      pile on top of each other, and the page is ~24px wider than the screen.
      Already the case before 2026-10-08 (checked against the previous
      commit), not caused by the Plan/Do or notes work. Spotted in
      screenshots on 2026-10-08.
- [ ] **Native `<select>` dropdowns and Chrome on Wayland.** On 2026-10-08
      opening the project filter showed a large white popup, and a few clicks
      later all of Chrome crashed (Flatpak Chrome 155, Wayland, SIGILL in the
      browser process). A plain `<select>` popup is drawn by Chrome, not the
      page, so this is a browser bug, not Horizon's. Only worth replacing
      the three list-control dropdowns with in-page ones if it keeps
      happening.

## Align with the manifesto

Gaps between the app and `design/manifesto.md`, found reviewing the app
against it on 2026-10-08 (see also `design/manifesto-review.md`). The
numbers are manifesto principles. Items marked **Needs a decision** wait on
one of the manifesto's open questions.

### Ready to build

- [ ] **Group the Plan view by area → project → task.** Decided
      2026-10-08 (see `design/manifesto.md`, principles 4 and 13): areas are
      roles, each with its own head space, and the plan should be reviewable
      one role at a time. Today Someday is grouped by project only
      (`groupByProject` in `src/lib/taskListView.ts`). Unassigned projects
      and loose tasks still need a place at the bottom.
- [ ] **Rename the Personal toggle to Home.** Decided 2026-10-08: the user
      thinks of the split as home and work. Label change only: keep the
      stored `commitment` value `'personal'` so no data moves, and update
      `@personal` in quick-add (accept `@home` too?), the help page and any
      copy that says "Personal".
- [ ] **Frame areas as roles in the app.** The manifesto (principle 4)
      says an area is a role you hold (Homeowner, Parent), not a topic. The
      new-area placeholder ("e.g. Home, Health, Work") and the help page's
      examples are topics; "Work" also clashes with the Home/Work split.
      Switch to role examples.
- [ ] **Stop the project story from forgetting.** (9) The narrative
      compresses itself daily, folding every entry but the latest into a
      running-total sentence (`compressNarrative` in `src/lib/narrative.ts`),
      so a day later the detail of what was done is gone. That contradicts
      "don't lose what happened". Options: stop compressing, compress only
      entries older than the archive window, or keep full history and only
      *display* it condensed. Pairs with the archive item under Up next.
- [ ] **Make drift visible, not just the last hop.** (10) A task records
      only where it was last moved from ("deferred from Tomorrow"). Track a
      deferral count, and when the task first entered Do, so a task that
      has slid ten times looks different from one that moved once.
- [ ] **Let the plan be worked from the project.** (3, 7) The plan's shape
      is project → tasks, but the project drawer's task list is read-only:
      you can't move a task into Today/Tomorrow, or open its breakdown and
      notes, from there. You have to find it again in Someday.
- [ ] **Give each role a standard.** (4, 13) Add an optional one-line
      "standard to keep" to an Area of Responsibility (e.g. *Homeowner: the
      house is safe, warm and not falling apart*), shown in the area view
      and used by the review.
- [ ] **Help pruning the plan.** (3) Pruning is healthy, but nothing helps
      do it. Ideas: show how long a Someday task has sat untouched, and
      make "this isn't happening" a quick, unashamed delete.
- [ ] **Drop "schedule" wording from the plan.** (2, 3) The sidebar's
      Someday box says "parked — review to schedule", and quick-add labels
      its horizon chip "schedule". The plan isn't scheduled; moving into Do
      is a commitment. Reword (e.g. "review your plan", "goes to").
- [ ] **Nudge towards a concrete next step on entering Do.** (6) When a
      task moves into Today/Tomorrow and has no breakdown yet, gently
      prompt to make it concrete (open the drawer, or a hint on the row).
      Keep it a nudge, not a gate.
- [ ] **Show whether Today is overloaded.** Manifesto principle 2: Today is
      cognitive load, and its right size follows how much work is really
      moving. Ideas, none decided: show how long a task has sat in Today, or
      compare tasks finished per day with tasks loaded.
- [ ] **A nudge on completion: "what's next for this project?"** Manifesto
      principle 12: finishing feeds the plan. Ticking a task off currently
      just strikes it through. Not decided.
- [ ] **A per-role review.** (13) The rhythm half of "two ways into the
      plan" has no support. This is the existing "real review mechanism"
      item under Up next and "Scheduled review cadence" under Later. Build
      it as one review, run one role at a time, asking whether the role is
      meeting its standard and which few important things move into Do.

### Needs a decision

- [ ] **Where captured work lands.** (2, 11) Quick-add defaults to Today,
      so capturing adds load to the Do list. The manifesto points to the
      plan as the default instead. Manifesto open question.
- [ ] **Deadlines.** Hard external deadlines have nowhere to live. Either
      say they belong in your calendar, or add a light "due by" marker on
      plan tasks that doesn't pull them into Do. Manifesto open question.
- [ ] **Now / Next naming.** Today/Tomorrow, the brand line ("today's list,
      tomorrow's plan") and the help page all still suggest dates.
      Manifesto open question.
- [ ] **The Home/Work wall.** Whether the other side should be invisible,
      or just out of the way with a way for something pressing to show.
      Manifesto open question.
- [ ] **How long history is kept.** Decides the archive window and what
      the project story keeps. Manifesto open question.
- Related existing items: "Waiting For" list and recurring tasks (both
  under Later) answer the manifesto's open questions on blocked work and
  upkeep; the archive item (Up next) is part of principle 9.

## Later — features worth considering (researched 2026-07-30)

Surveyed Things 3, OmniFocus, Todoist, TickTick, Amazing Marvin, and
Sunsama/Motion/Morgen (time-blocking tools). None of these are committed —
just candidates to weigh against Horizon's own design principles before
building.

- [ ] **Nested sub-areas** (Area → Sub-area → Project). Things 3 puts
      "Areas of Responsibility" at the top of its hierarchy the same way we
      now do — but if we want "Home - Finance" style grouping to be real
      structure instead of a naming hack, this is the fix.
- [ ] **Scheduled review cadence per Area/Project.** OmniFocus's standout
      GTD feature: you set a review interval (weekly, every 3 months...)
      and it surfaces due-for-review items in a dedicated view, instead of
      you having to remember. This is a natural extension of the Someday
      review we already have — could extend "review" to Areas/Projects
      generally, not just Someday tasks.
- [ ] **Natural-language date/time parsing** in quick-add — Todoist parses
      "tomorrow at 3pm" or "every Monday" directly out of free text. Ours
      currently only recognizes the four fixed horizon keywords; this would
      be a real upgrade to the same parser, not a new feature.
- [ ] **Recurring tasks** (daily/weekly/custom repeat rules) — TickTick and
      Todoist both have this; Horizon currently has no concept of a task
      that comes back. Directly relevant to a "things I want todo TODAY"
      app that will otherwise re-type the same task every day.
- [ ] **Tags/contexts, cross-cutting Project/Area** — classic GTD
      "contexts" (@calls, @errands) that TickTick and Amazing Marvin
      support as a second, independent dimension alongside Project — e.g.
      "everything I can do on the phone," regardless of which project or
      area it belongs to.
- [x] ~~**Subtasks/checklists within a task**~~ — folded into "Task
      notes: progress log, checklist, promote to project" under Up next.
- [ ] **Kanban/board view per project** — of the GTD-focused apps, only
      Todoist has this; an alternative way to view one project's tasks
      instead of only via the horizon-tabbed list.
- [ ] **"Waiting For" list** — a standard GTD list type for tasks blocked
      on someone else, distinct from Someday (which is "no date yet," not
      "blocked on a person").
- [ ] **Saved filters / custom views** — OmniFocus's "Perspectives": e.g.
      "everything high-priority regardless of horizon," or "everything in
      one Area regardless of horizon" — cuts across the existing
      horizon-tab and area-tree navigation.
- [ ] **Start-of-day review ritual for carried-over tasks** — Sunsama's
      pattern: each day opens with a deliberate pass over yesterday's
      unfinished Today items, asking you to explicitly reschedule/defer
      each one rather than letting them silently roll forward.
      *Note 2026-10-08:* Today/Tomorrow aren't dates any more ("now" and
      "next", see Plan vs Do), so a date-triggered prompt fits badly. If
      this comes back, it should be a review you start yourself, not one
      the calendar starts.
- [ ] **Habit tracker** — TickTick's recurring daily check-off items,
      distinct from one-off tasks (a streak, not a to-do).
- [ ] **A real AI-generated project narrative**, replacing the
      template-based one shipped 2026-07-31 (see Shipped). Would need a
      Lambda + secret (the same shape as the `ai-assist` pattern
      `CODING_GUIDELINES.md` references from an earlier project), called
      with the batch of just-completed task descriptions, to write an
      actual generated summary instead of a fixed sentence template. Bigger
      lift than the feature justified for a first pass; revisit if the
      template version feels too mechanical in practice.
- [ ] **A saved/default sort+filter per horizon tab.** The sort/filter
      controls shipped 2026-07-31 (see Shipped) reset to "Any priority /
      Any project / Sort: Priority" on every reload and are shared across
      all the horizon tabs (switching tabs doesn't reset them, since
      TaskList is one long-lived component instance). Worth revisiting if
      that shared-across-tabs behavior turns out to be the wrong call in
      practice, or if a per-tab remembered preference is wanted.

## Infrastructure

- [ ] Drag-and-drop project reassignment doesn't work on touch devices
      (plain HTML5 DnD has no touch backend) — the project drawer's "Move
      to area" control is the only touch-compatible path today. Matters if
      Horizon is ever used on a phone/tablet.
- [ ] Production JS bundle is ~910KB (mostly `aws-amplify` +
      `@aws-amplify/ui-react`) — Vite already flags this. Not a problem
      yet; revisit with code-splitting if load time becomes noticeable.

## Shipped

- [x] Logo mark — four concentric rings, one per horizon (Someday
      outermost, Today innermost/nearest), reusing the exact colors already
      used for horizon tabs/dots/chips. Live-themed via CSS `var()` in the
      header (`src/components/Logo.tsx`); a static hex version with a
      `prefers-color-scheme` media query for the browser-tab favicon
      (`public/favicon.svg`), since a favicon can't see the app's own CSS.
- [x] Personal/Work commitment toggle — filters the whole app; see
      `design-principles.md`'s "Personal/Work is a second, independent
      filter" entry.
- [x] Rename an Area, Project, or Task — pencil icon turns the label into a
      text box; Enter or clicking away saves, Escape reverts. Doesn't
      address the underlying "Home - Finance" naming-as-hierarchy workaround
      (the nested sub-areas idea above still stands) — it only fixes typos
      and outdated names, not the lack of real sub-structure.
- [x] Delete an Area, Project, or Task, each behind a Yes/No confirmation
      that states the specific consequence (project/task counts affected).
      Deleting an Area unassigns its Projects; deleting a Project unlinks
      its Tasks. Neither cascades further — Tasks and Projects are never
      deleted just because their parent was.
- [x] ~~Edit a project's name without opening its drawer first~~ — resolved
      as a side effect of the hover-reveal experiment below: rename now
      lives directly on the sidebar tree row too.
- [x] Hover-reveal rename/delete icons rolled out to the whole app (settled
      design principle, not just the sidebar trial it started as) — task
      rows, the project drawer's title, the sidebar's area header, and the
      sidebar's project row all hide their edit/delete icons until the
      mouse (or keyboard focus) is on that specific item. Verified keyboard
      reachability holds even where a row has no preceding focusable
      sibling (the project drawer's title) via a wider focus scope on
      `.project-drawer` itself. See design-principles.md.
- [x] Completed tasks are purged 24h after completion; each project's
      drawer keeps a running natural-language "Progress" narrative built
      from what got purged, compressing to a single running-total sentence
      once a day so it doesn't grow forever. Debug-only manual triggers
      (Ctrl+Alt+Shift+D, `scottejames@gmail.com` only) simulate both steps
      instantly for testing. See design-principles.md's "Completed tasks
      fade into a project's narrative, then get purged" entry — including
      two real limitations worth remembering: the narrative is
      template-generated text, not a real AI summary (see the Later
      section below), and the 24h cycle only runs while the app is open
      (client-side interval, no scheduled backend job).
- [x] Each Area's collapsed/expanded state persists across reloads —
      `localStorage`, keyed by area id (a fixed key for the synthetic
      "Unassigned" bucket, which has no id of its own).
- [x] Sort and filter within a horizon list — a search box (matches the
      description), a priority filter, a project filter (including "No
      project"), and a sort mode (Priority / Alphabetical / Project),
      added above each horizon's task list. The open-before-deferred-
      before-done grouping is always the primary sort key regardless of
      mode — a done task never jumps back above open ones. Pure filter/sort
      logic lives in `src/lib/taskListView.ts` with its own unit tests, not
      inline in the component.
- [x] Edit a task's priority after it's created — the priority "signal"
      bars are now a dropdown (`updatePriority` in `TaskStoreContext`),
      not just a fixed indicator set at capture time.
- [x] Rapid multi-task capture scoped to a project — a quick-add inside the
      project drawer (`ProjectRapidCapture` in `ProjectDrawer.tsx`) that
      stays open and refocuses after each add, always links to the open
      project, and defaults to Someday unless a schedule keyword is typed
      (the one deliberate difference from the main capture bar, which
      defaults to Today). Required adding `horizonExplicit` to
      `parseQuickAdd`'s return so a caller can tell "no keyword typed" apart
      from "the keyword was today" and pick its own default.
- [x] One-click rescheduling — the "Defer ▾"/"Schedule ▾" dropdown on each
      task row is replaced by three always-visible, color-coded buttons
      (one per horizon the task isn't currently on), applied uniformly
      across all four horizons, not just Someday. See design-principles.md's
      "Rescheduling is one click, not two".
