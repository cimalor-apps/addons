# Changelog

All notable changes to the Cimalor modules for Odoo 18.0, 19.0 and 20.0. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow the Odoo Apps Store
convention `<series>.<major>.<minor>.<patch>`, where the series (`18.0`, `19.0` or `20.0`)
matches the Odoo version. The same functional version number means the same features in every series.

## cimalor_team_todo — Team To-Do

### [20.0.2.1.1] - 2026-11-24

#### Added

- First release for Odoo 20.0, with the same features as 19.0.2.1.1.

#### Changed (differences from 19.0)

- Security moves to `security/ir.access.csv`. Odoo 20 removes `ir.model.access` and
  `ir.rule` and merges both into `ir.access`: users create, read and update the tasks they
  own; administrators get every operation on every task. Same behaviour as 19.0.
- The module name, summary and description are now translated from the module's own
  `.pot`, so they appear in Spanish in the Apps menu.

### [18.0.2.1.1] - 2026-10-06

#### Changed

- Same changes as 19.0.2.1.1: support address `support@cimalor.com` in the welcome task
  (existing databases keep the old one, by design), and the reply-time wording of the Store
  page and README, which now applies to email only.

### [19.0.2.1.1] - 2026-10-06

#### Changed

- Support address in the welcome task is now `support@cimalor.com` (was
  `soporte@cimalor.com`). The task is created only on install from a `noupdate` template,
  so databases that already have it keep the old address: it is content the administrator
  may have edited, and an upgrade does not rewrite it.
- Store page and README: support at `support@cimalor.com`. "We aim to reply within 48 to 72
  business hours" applies to email only; GitHub issues have no fixed reply time.

### [18.0.2.1.0] - 2026-09-29

#### Added

- First release for Odoo 18.0, with the same features as 19.0.2.1.0.

#### Changed (differences from 19.0)

- Roles hang from the `Team To-Do` module category through `category_id`, because
  `res.groups.privilege` does not exist in 18.0. The user form shows them as a User /
  Administrator selector under _Other_.
- The install hook reads and writes group members through `users` instead of `user_ids` and
  `all_user_ids`.

### [19.0.2.1.0] - 2026-09-09

#### Added

- Welcome task for each administrator on install, explaining shared stages, single
  ownership, roles and where to configure things. Same pattern as the onboarding to-do of
  Odoo's To-Do app: QWeb template rendered in the user's language, no notification sent,
  created only at install.

### [19.0.2.0.0] - 2026-09-09

#### Changed

- **Renamed** the module from `todo_team` to `cimalor_team_todo` and the display name from
  "ToDo Team" to "Team To-Do". Models are now `team.todo.task` and `team.todo.stage`. The
  previous name was never published, so there is no migration path from it.
- **One owner per task.** `user_id` replaces the former multiple assignees and is required.
  Reassigning a task removes it from the previous owner's board.
- Deadline shown on the kanban card with the `remaining_days` widget: red when overdue,
  orange when due today, hidden once the task is done.
- Manifest signature: author `Cimalor`, website `https://cimalor.com`.

#### Added

- Store listing: icon, description page (`static/description/index.html`) and screenshots.
- `README.md` for the module.

### [19.0.1.0.0] - 2026-08-31

- First version, as `todo_team`: team tasks with shared stages and several assignees, user
  and administrator roles, record rules, default stages, kanban/list/form views, Spanish
  translation and tests.

## cimalor_team_todo_project — Team To-Do: Project link

### [20.0.1.1.0] - 2026-11-24

#### Added

- First release for Odoo 20.0, with the same features as 19.0.1.1.0. No code changes
  were needed.

### [18.0.1.1.0] - 2026-09-29

#### Added

- First release for Odoo 18.0, with the same features as 19.0.1.1.0.

#### Fixed (difference from 19.0)

- The project link on the kanban card sets `active_id` to the project before returning the
  action of the Project app. In 18.0 that action does not set it, and the web client fills it
  with the team task, so the list would have been filtered by the wrong project.

### [19.0.1.1.0] - 2026-09-09

#### Added

- The project name on the kanban card is a link that opens the task list of that project
  (`action_open_project_tasks`, delegating to the Project app).
- Project field in the search view and _Project_ group-by.
- Store listing: icon, description page and screenshot. `README.md` for the module.

#### Changed

- **Renamed** from `todo_team_project` to `cimalor_team_todo_project`; display name
  "Team To-Do: Project link".

### [19.0.1.0.0] - 2026-08-31

- First version, as `todo_team_project`: optional `project_id` on team tasks, shown on the
  form, list and kanban; auto-installed when the Project app is present.

## cimalor_project_status_board — Project Status Board

### [20.0.0.1.12] - 2026-11-27

#### Changed

- Same changes as 19.0.0.1.12: Configuration for Project administrators (Settings for Odoo
  administrators), Date Risk with each person's own projects, Team Activity and the daily
  email against the full working day, and allocated hours read only once the project is
  saved.

#### Fixed

- The labels of the card icons (hours margin, days margin, last comment) are translated
  again: they were lost when the icons moved to Material Symbols in 20.0.0.1.11.

### [20.0.0.1.11] - 2026-11-24

#### Added

- First release for Odoo 20.0, with the same features as 19.0.0.1.11.

#### Changed (differences from 19.0)

- Security moves to `ir.access`, which replaces `ir.model.access` and `ir.rule` in Odoo 20.
  Same rights as 19.0: Project users update the projects they can see (and the module still
  limits which ones they may change), each person reads their own Workload, Capacity and
  timers, and Project administrators see everybody's.
- A private project's change history opens to its team members (`allowed_internal_user_ids`)
  instead of its followers, the same as the project itself in Odoo 20.
- The Team Activity, Queue Timeline and timer widgets run on Owl 3: props declared with
  `useProps`, state with `proxy`, and templates that read the component through `this.`.
- Icons use Odoo 20's Material Symbols instead of Font Awesome, which Odoo 20 no longer
  loads: the timer buttons (`play_arrow`, `stop`) and the card icons.
- Working days come from `_work_intervals_batch` with `resources_per_tz`, and the
  excluded-projects filter is read with `ir.config_parameter.get_str`, both new in Odoo 20.

### [19.0.0.1.11] - 2026-11-22

#### Changed

- The Configuration menu (Settings, Reasons, Stages) is for Odoo administrators only,
  not Project administrators. Odoo administrators can manage reasons even without the
  Project administrator role.
- Daily email: a recipient who is not a Project administrator gets only their own
  projects at risk and overdue follow-ups (the ones they manage or have tasks in, as in
  My Projects), besides their own activity.

#### Fixed

- Project form: the task lines no longer show the trash icon, which deleted the task
  itself. Tasks are deleted from the Project app.

### [19.0.0.1.10] - 2026-11-22

#### Changed

- Settings › Users Left Out of the Reports becomes **Employees Left Out of the
  Reports**: the reports are about the people who log time, who are employees, so the
  list offers employees with a user instead of every user. The upgrade turns each user
  already in the list into their active employee in the same company.

### [19.0.0.1.9] - 2026-11-19

#### Added

- Daily email: team activity (each person on a card, with their hours of the last
  working days against their capacity and their running timer), projects at risk (hours
  or days margin negative) and overdue follow-ups. Recipients and the time of the next
  email in Settings › Project Status Board › Daily Email; it then repeats every day at
  that time. Each recipient gets what they can see in the reports. Sent through the
  database's own outgoing mail server.
- Settings › Users Left Out of the Reports: people, such as managers who do not log
  project work, who do not appear in Team Activity, Workload, Capacity, Queue by Person
  or the daily email. Their tasks still count for the projects' margins, and a person
  who only sees themselves keeps seeing themselves.

#### Changed

- Team Activity: each person is a card of their own, apart from the next one, so the eye
  can tell where each person starts.
- Store page: the daily email and the users left out of the reports, the Team Activity
  screenshot retaken with the cards, and a screenshot of the daily email.

### [19.0.0.1.8] - 2026-11-17

#### Changed

- Store page: Queue by Person and Team Activity, with their screenshots, and the hour
  bank settings; every screenshot retaken with the current cards.
- Team Activity: a timer running for less than an hour reads "51 min", not "0 h 51 min".

### [19.0.0.1.7] - 2026-11-17

#### Added

- Reporting › Team Activity, in place of Latest Changes: what each person is on now
  (their running timer, live; a timer left running since another day says since when)
  and the hours they logged by project over the last five working days, each day
  against their capacity. At most five projects per person, the running timer's first;
  the rest are added up as other projects. Each person sees themselves, Project
  administrators everybody.

#### Removed

- The Latest Changes menu. State changes are still logged and shown in each project's
  chatter.

### [19.0.0.1.6] - 2026-11-15

#### Fixed

- Queue by Person scrolls down: with many people or projects the rest of the view was
  cut off at the bottom of the window. The row of days stays in sight while scrolling.

### [19.0.0.1.5] - 2026-11-15

#### Changed

- Queue by Person: one row per project under each person instead of one per task, so
  the view stays readable with many tasks. The row adds up the person's hours and tasks on
  the project, shows the stretches they work on it (a light band across the gaps where
  other projects come in between) and the project's delivery date as the diamond; it is
  red when their part ends after that date, the same rule as the days margin.

### [19.0.0.1.4] - 2026-11-15

#### Changed

- Queue by Person: one row per task under each person, with its bar and its own due date
  (a diamond) on that row; the axis reaches the farthest due date (about six months at
  most), due dates already passed are written next to the bar and the farthest ones at
  the edge. The person's row keeps their capacity, late count and a summary bar.

### [19.0.0.1.3] - 2026-11-15

#### Added

- Settings › Excluded Tasks: a filter on tasks. Matching tasks, such as the ones
  holding an hour bank's balance, never count as work (pending work, Workload,
  Capacity, queue).
- Hour banks: projects with such tasks count only their requests, the other tasks.
  Their hours margin is the requests' estimate minus their time (green, or red once a
  request goes over). Without open requests they go on hold by themselves with the new
  reason _Hour bank without requests_, and come back to In Progress with the next one;
  a note in the chatter each time, no notice to the manager.
- Reasons can need no date (_Requires Date_): their projects are not flagged as missing
  data, and the card shows the reason alone.
- Card badges _No open tasks_ (in progress with nothing left to do) and _Hour bank_.
- Reporting › Queue by Person: a timeline with one row per person and one bar per task
  in queue order, from the day it starts to the day it ends at the person's capacity;
  red when it ends after its due date, which is marked. Same queue as the days margin,
  computed when opened; each person sees their own queue, Project administrators
  everybody's. A view of the module's own, as Odoo's Gantt is Enterprise.

#### Changed

- Capacity report: fixed column widths, so the headers read whole, and a _Waiting
  Hours_ column: the part of the pending hours that belongs to waiting projects, real
  work blocked until the customer answers. Pending minus waiting is what can be done
  now.

### [19.0.0.1.2] - 2026-11-13

#### Added

- Settings › Excluded Projects: a filter on projects, with Odoo's domain editor, in
  Project's settings page (Odoo administrators). Projects matching it, such as hour banks,
  leave the boards, Date Risk, Latest Changes, Workload, Capacity and everybody's queue;
  Project keeps them as they are. Applied when the setting is saved, when projects are
  created or written, and once a day for fields that change without a write.

#### Changed

- Kanban card: project name and customer on one line each, cut with an ellipsis and shown
  whole on hover; the last comment reads "Ana · 12/11 · comment" (first name, day/month).

### [19.0.0.1.1] - 2026-11-12

#### Fixed

- Users without HR rights could no longer read employees once the module was installed
  (AccessError on "Daily Admin Time", seen in Enterprise timesheet validation). The field
  is now for HR users only, as Odoo requires of employee fields that are not on the public
  profile; the capacity still reads it.

### [19.0.0.1.0] - 2026-11-12

#### Added

- Board of projects by lifecycle state on Project's own stages. Each stage gets a state
  type (To Start, In Progress, Waiting, On Hold, Done); the four native stages are typed on
  install and two stages are added, Waiting and On Hold (folded).
- Waiting and On Hold ask for a reason, a follow-up or restart date and, for catch-all
  reasons, a note. Waiting always depends on the customer; On Hold also asks who it depends
  on (customer, supplier or us). Required on the project form only, so dragging a card is
  never blocked: the card is flagged instead.
- Ten starting reasons, editable under Configuration › Reasons.
- History of every state change (`cimalor.project.state.log`), read and create only, and a
  chatter note when a project starts waiting or goes on hold.
- Project form with the state as buttons, the state sentence, and the main tasks as a
  to-do list with planned and spent hours. Ticking a task closes it through its state and
  never touches its planned hours. Tasks can be reordered by dragging.
- Timer on each task of the project form: live counter, one running timer per user, and a
  stop dialog with a required comment that logs a standard timesheet line (one minute at
  least). Play on another task first asks for the running one's comment. A green dot on the
  kanban card shows that somebody is timing the project.
- Last timesheet comment of the project on its kanban card, on one line as "User · date ·
  comment". The state sentence leaves out the state, which the column already shows:
  "Since 23/10/2026: reason" for Waiting, "Until 15/01/2027: reason" for On Hold.
- Hours margin of each project: allocated hours left minus the pending work of its open
  main tasks (planned minus spent, never below zero; tasks without estimate count zero).
  A traffic light on the card and the form: red over budget, amber tight (under 10 % of
  the allocated hours), green with room; grey "No Budget" without allocated hours, none
  once done. Board filters _Over Budget_ and _Hours at Risk_.
- Reporting › Workload: pending hours of the open main tasks per person, project stage
  and due date (the task's deadline or the project's delivery date), in pivot, graph and
  list. Hours split evenly among the people on a task; unassigned tasks count for the
  project manager; finished projects left out. Each person sees their own load, Project
  administrators everybody's.
- Reporting › Capacity: one line per person with daily and weekly capacity for tasks
  (working schedule minus a daily admin time, 1 h by default, set on the employee next to
  the schedule), pending hours, weeks of work, the day the queue ends and, apart, the
  hours of projects on hold. The queue end counts approved time off and public holidays
  (Odoo's resource leaves, so Time Off is not a dependency) and starts with what is left
  of today after the hours already logged. Same visibility as Workload.
- Days margin of each project, from the work queue of its people: each person works
  through their tasks by due date at their daily capacity; the project's forecast end is
  when its last open task ends, and the margin is the working days from it to the
  delivery date (company schedule). Traffic light on the card and the form: red late,
  amber tight (2 working days or less), green on time; grey without delivery date or
  when somebody has no working schedule; none on hold or done. Who it is late because
  of, on hover. Computed when read, never stored, because it depends on the other
  projects of the same people. Board filters _Late_ and _Date at Risk_, and
  Reporting › Date Risk with the projects at risk.
- Spanish translation.

#### Fixed

- Changing the delivery date of a project without start date was silently not saved:
  Project treats start and end as a range and drops a new end date without a start. The
  app fills in the start date with the project's creation day (or the delivery date if
  earlier) when it saves the delivery date.

#### Notes

- Installing turns on Project's _Project Stages_ setting; uninstalling does not turn it off.
- Project users get write access to projects (not create or delete), only on the projects
  they manage or have tasks in; checked in `write()`, because Odoo OR-s the record rules of
  a user's groups. The project manager gets an activity when somebody else changes the
  state.
- Two boards: My Projects (managed or with tasks) and All Projects.
- Reporting › Latest Changes: every state change of the projects the user can see, with
  from and to stage, reason, comment and who. The history follows the visibility of its
  project, as Project's own rule for employees.
- On uninstall, Waiting and On Hold are deleted only when no project is in them; a stage in
  use stays as an ordinary Project stage.
- Depends on `project` and `hr_timesheet`. Projects created before the install have no
  history until their first state change.
