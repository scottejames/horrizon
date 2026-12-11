# Critical review of the manifesto

Written by Claude on 2026-10-08. It compares `manifesto.md` with established
planning methods and research, to answer three questions: does it make
sense, does it match good practice, and what's missing?

**About the evidence.** Most sources below are secondary: summaries, blogs
and forum threads describing the original books. That's enough to check
the main ideas, but not exact wording. Where a claim rests on one weak
source, it's flagged.

## Verdict

The manifesto is coherent and well grounded. Almost every principle has a
recognised precedent, and two of its central ideas are close to existing
frameworks under different names:

- **Today / Tomorrow / Someday** is effectively Janna Bastow's **Now /
  Next / Later** roadmap, applied to one person instead of a product team.
- **Areas as roles** is effectively Stephen Covey's **roles-based weekly
  planning** from *First Things First*.

What's distinctive is the combination: a hard line between Plan and Do,
roles as separate head spaces, and work only becoming "workable" once it
moves into Do. The weaknesses aren't in what it says, but in what it
leaves out, and in a few places where the app currently works against it.

## Principle by principle

| # | Principle | Precedent | Assessment |
|---|---|---|---|
| 1 | Planning and doing are separate | GTD's Someday/Maybe list kept apart from projects and next actions. Newport's "holding tank" for waiting projects. | Sound. Standard practice. |
| 2 | Do a little at a time; Today is cognitive load | Personal Kanban's "limit work in progress". Burkeman's fixed-volume productivity (a cap of about three active items, *per one secondary source*). Newport's "do fewer things". Masicampo & Baumeister on unfinished goals occupying the mind. | Sound and well supported. Choosing an adaptive limit ("follow how much work is really moving") over a fixed number is the more sophisticated Kanban position, but it needs a signal to follow (see risk 6). |
| 2 | Now and next, not dates | Now / Next / Later roadmaps drop dates on purpose, because certainty falls the further out you look. | Sound. Very close match. |
| 3 | The plan holds everything, and can be cluttered | GTD Someday/Maybe. | **Partly at odds with practice.** Unbounded Someday lists are GTD's best-known failure (risk 1). The pruning paragraph added after this review addresses it. |
| 4 | Areas are roles, each its own head space | Covey: plan each role separately. PARA: an area is "a sphere of activity with a standard to be maintained over time". GTD's "areas of focus". | Sound. PARA's "standard to be maintained" was the missing piece; it's now in the manifesto. |
| 5 | Home and Work is the biggest split | Not a named framework, but common in practice (separate lists, separate tools). | Reasonable. See risk 7 on things that cross the line. |
| 6 | Moving into Do is a commitment | Newport's pull-based workflow. Kanban "pull". | Sound. Added after review: a task entering Do should be a concrete next step (GTD's "next physical, visible activity"). |
| 7 | Each side breaks things down one level | GTD: project, then next action. | Sound. |
| 8 | I structure my own work | No direct precedent. Most systems prescribe structure (checklists, sub-tasks). | A deliberate, defensible departure. The cost is that free text can't drive automation (see `TODO.md` on promote-to-project). |
| 9 | Don't lose what happened | PARA's Archives. | Sound in principle. **The app currently contradicts it** (risk 5). |
| 10 | Notice the drift | Mark Forster: open lists let low-priority items roll forward until a backlog builds. | Sound. **The app only half supports it** (risk 8). |
| 11 | Capture first, organise later | GTD capture. Masicampo & Baumeister: making a plan for an unfinished goal reduced its mental intrusion in their studies. | Sound. **Conflicts with the app's quick-add default** (risk 4). |
| 12 | Finishing feeds the plan | GTD's natural planning: what's the next action on this project? Kanban pull. | Sound. Not yet reflected in the app. |
| 13 | Two ways into the plan | GTD: the weekly review is the main thing that makes the system work. Covey: big rocks chosen per role, every week. | Sound. Added after review: the rhythm is where important-but-not-urgent work gets chosen, and it's what makes the plan trustworthy. |

## Risks and tensions

1. **Clutter versus trust.** "The plan can be cluttered" invites the most
   common failure in GTD: Someday lists grow without end, and people stop
   reviewing them once they're too long. Masicampo & Baumeister's result
   only holds if the plan is trusted. A plan nobody reviews gives no relief.
   *Addressed* by adding "pruning is healthy" to principle 3. The app still
   gives no help with pruning.

2. **Pulling on demand favours urgent over important.** If work mostly
   enters Do "when I need work", whatever shouts loudest wins. Covey's
   whole argument is that important-but-not-urgent work loses unless it's
   chosen deliberately. *Addressed* in principle 13. It depends on the
   review actually happening, which the app doesn't support yet.

3. **No dates means no deadlines.** Dropping dates is right for *when I'll
   work on something*, but some work has a real external deadline. GTD
   keeps those on a calendar, separate from the lists. The manifesto is
   silent on this. **Outstanding.**

4. **Capture defaults to Do.** The app's quick-add puts new tasks on Today
   unless told otherwise, so capturing *adds load to the Do list*. That
   goes against principles 2 and 11, and against Forster's argument that
   new work shouldn't land on today's list. It does match the app's
   original premise ("things I want to do today"), so it's a real choice,
   not a bug. **Outstanding.**

5. **"Don't lose what happened" versus the app's clean-up.** Two app
   behaviours lose history today. Finished tasks are deleted after 24
   hours, along with their breakdown and notes. And the project narrative
   *compresses itself daily*, collapsing all but the latest entry into a
   running total, so the detail of what was done is gone after a day. The
   archive item in `TODO.md` covers the first. Nothing covers the second.

6. **An adaptive limit needs a signal.** "Today should follow how much work
   is really moving" is good Kanban thinking, but honesty alone is a weak
   control. Kanban's answer is **work item age**: how long an unfinished
   item has been in progress, used as an early warning. The app shows
   neither age nor throughput.

7. **The Home/Work wall.** Keeping the two apart serves focus, but a strict
   toggle means a pressing item on the other side is completely invisible.
   Some roles also straddle the line (health affects both). Not a flaw in
   the principle, but the manifesto should say whether "invisible" is
   intended or just "out of the way".

8. **Drift is only half visible.** The app records only the last move
   ("deferred from Tomorrow"), not how many times a task has slid, or since
   when. A task that has bounced between Today and Tomorrow ten times looks
   the same as one that moved once.

9. **The names suggest dates.** The manifesto defines Today and Tomorrow as
   "now" and "next", but the labels still say days, and the brand line
   reads "today's list, tomorrow's plan". Bastow's framework uses Now /
   Next / Later precisely to avoid that confusion.

10. **Rigid plans can backfire.** The same researchers later reported that
    overly specific plans can hurt when circumstances change. The
    manifesto's stance that the app nudges rather than enforces is already
    the right answer. This is a reason to *keep* that stance.

## What changed in the manifesto because of this review

These are additions you haven't explicitly approved. Cut any that don't
sound like you.

- **Principle 3:** Someday is a promise to reconsider, not to do. Pruning
  is healthy.
- **Principle 4:** each role has a standard to keep (from PARA), which is
  the question a review asks.
- **Principle 6:** a task entering Do should be a concrete next step (from
  GTD).
- **Principle 13:** the review is where important-but-not-urgent work is
  chosen per role (from Covey), and it's what makes the plan trustworthy
  (from Masicampo & Baumeister).
- **A new "Ideas this shares with others" section** naming the precedents.

## Outstanding areas to update

These are now the manifesto's open questions:

1. **Where captured work lands:** the plan or Today (risk 4).
2. **Where deadlines live:** your calendar, or a "due by" marker in the
   plan (risk 3).
3. **Where blocked work goes:** a "waiting for" place, or not (GTD keeps a
   separate Waiting For list).
4. **Upkeep:** repeating chores that come with a role. Part of this model,
   or separate?
5. **Names:** keep Today/Tomorrow, or switch to Now/Next (risk 9)?
6. **The Home/Work wall:** invisible, or just out of the way (risk 7)?
7. **How long is history kept?** "Don't lose what happened" needs a limit:
   forever, or long enough to reflect on? The answer decides how the
   archive and narrative compression should behave (risk 5).

## Sources

- [GTD Someday/Maybe list: keeping it from becoming a black hole (FacileThings)](https://facilethings.com/blog/en/the-someday-maybe-list-how-to-keep-it-from-becoming-a-black-hole)
- [GTD Someday/Maybe list (Super Productivity)](https://super-productivity.com/blog/gtd-someday-maybe-list/)
- [Getting Things Done overview (IONOS)](https://www.ionos.com/digitalguide/startup/productivity/getting-things-done-gtd.md)
- [GTD forum: developing areas of focus lists](https://forum.gettingthingsdone.com/goto/post?id=115764)
- [What is the next action? (FacileThings)](https://www.facilethings.com/blog/en/what-is-the-next-action)
- [What's the next action? (Productive Flourishing)](https://productiveflourishing.com/next-action/)
- [The principle behind Covey's Big Rocks (Any.do)](https://www.any.do/blog/?p=8344)
- [Big rocks, priority planning (WeekPlan)](https://weekplan.net/academy/glossary/big-rocks/)
- [Merrill Covey weekly worksheet (Wikimedia)](https://c.enwp.org/wiki/File:MerrillCoveyWeeklyWorksheet.png)
- [Masicampo & Baumeister 2011, "Consider it done!" (APA supplemental material)](https://supp.apa.org:443/psycarticles/supplemental/a0024192/a0024192_supp.html)
- [Brain clutter: what's left undone lingers (MindBlog)](https://mindblog.dericbownds.net/2010/11/brain-clutter-whats-left-undone-lingers.html)
- [Baumeister: when making a specific plan for a goal hinders success](https://roybaumeister.com/2012/06/16/committed-but-closed-minded-when-making-a-specific-plan-for-a-goal-hinders-success/)
- [Personal Kanban (Planet Lean)](https://www.planet-lean.com/articles/personal-kanban-work)
- [Jim Benson on Personal Kanban (Tech Lead Journal)](https://techleadjournal.dev/episodes/97/)
- [Convincing teams to limit WIP (InfoQ)](https://www.infoq.com/news/2014/12/convince-limit-WIP)
- [The PARA method (Big Think)](https://bigthink.com/smart-skills/para-method-organize-digital-lives-4-simple-categories/)
- [PARA areas in a task manager (MacPowerUsers forum)](https://talk.macpowerusers.com/t/those-using-fortes-para-method-what-do-you-put-in-areas-in-your-task-manager/32158)
- [Embrace your limits: tips from *Four Thousand Weeks*](https://damonashworthpsychology.com/2026/04/09/embrace-your-limits-11-productivity-tips-from-4000-weeks/)
- [*Four Thousand Weeks* (Penguin)](https://penguin.com.au/books/four-thousand-weeks-9781784704001)
- [Now-Next-Later roadmaps (ProdPad)](https://www.prodpad.com/?p=8171)
- [Now-Next-Later roadmapping with Janna Bastow (Userlist podcast)](https://userlist.com/podcast/now-next-later-roadmapping-with-janna-bastow/)
- [*Do It Tomorrow* review (ACCA)](https://www.accaglobal.com/gb/en/student/sa/features/book-reviews-do-it-tomorrow.html)
- [*Do It Tomorrow* template (MyLifeOrganized)](https://www.mylifeorganized.net/support/templates/do-it-tomorrow)
- [*Slow Productivity* review (All Science)](https://allscience.substack.com/p/book-review-slow-productivity)
- [Switching to pull-based productivity](https://themoneyloaf.substack.com/p/switching-to-a-pull-based-productivity)
- [Aging work in progress (KanbanZone)](https://kanbanzone.com/2019/aging-work-in-progress/)
- [The Kanban Pocket Guide: basic metrics of flow (ProKanban)](https://prokanban.org/blog/the-kanban-pocket-guide-chapter-6-the-basic-metrics-of-flow)
- [Work in progress and work item age (Scrum.org)](https://www.scrum.org/resources/blog/how-optimize-value-delivery-controlling-work-progress-and-work-item-age)
