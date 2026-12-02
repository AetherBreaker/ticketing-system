# Decisions

Owner decisions are marked **(owner)**; Claude's implementation calls are marked **(Claude)** and stand until the owner
says otherwise.

## Settled

1. **Foundation: our own application, built from scratch** (owner, 2026-11-24: Odoo is "just too heavy for what we
   need"). Replaces Odoo Community 20 (chosen 2026-11-20, trialled, then dropped). Stripped to the modules we needed,
   Odoo still carried about 178k lines of Python, 242k of JavaScript and 56k of XML; its strengths, breadth and live
   configurability, were what we were removing; and the simple interface and modes (R5.1, R5.3) meant patching its
   web client. The Odoo-era decisions (fork, module cuts, launcher, trial) are in git history up to commit ca3c8a7.
2. **Public repository, devkit-managed** (owner, 2026-11-20).
3. **Reachable from the open internet** (owner, 2026-11-20), so releases with security fixes are taken promptly.
4. **Tickets are ordinary tasks** (owner, 2026-11-23). Email intake polls a Zoho inbox (such as IT's) and makes each
   new email a task in a team's queue; recategorizing is a team change, which the task's history records.
5. **Browser tests use Playwright** (Claude, at the owner's request, 2026-11-23): Python under pytest like the rest of
   the project, run in Firefox, testing what users see, interface modes included.
6. **Database: Postgres** (owner, 2026-11-24). Coolify runs it and backs it up on a schedule. Automations built or
   imported in the interface (R4.5) are stored in it as their Python source and loaded from there (owner,
   2026-11-24), so its backups cover them.
7. **Backend: Django** (owner, 2026-11-24), for its mature sign-in, sessions, CSRF protection, migrations and admin
   panel, so we don't secure those ourselves.
8. **Frontend: Django serves a JSON API to a separate frontend app** (owner, 2026-11-24). Chosen over Inertia, and
   over server-rendered pages with HTMX (too limiting for designing the frontend). Inertia's estimate was 10–15% less
   development time, but Claude's experience with the API pattern makes it the safer bet: its extra cost is
   predictable, while Inertia's Django adapter trails Inertia by months and its v3 support postdates Claude's
   training. Safeguards for the spec: one shared visibility rule and one shared edit rule used by every endpoint;
   TypeScript types generated from the API; one fixed way to refresh data after a change; a reload prompt when a
   deploy has made an open page out of date.
9. **API library: Django Ninja** (Claude, at the owner's request, 2026-11-24), over Django REST Framework. Typed
   Pydantic request and response definitions, which suit pyright and generate the API description the TypeScript
   types come from; it lists Django 6.1 and Python 3.15 support, where `drf-spectacular` (DRF's API description)
   doesn't yet list Django 6.1.
10. **Django serves the built frontend from the same address as the API** (owner, 2026-11-24), so the browser sends
    Django's session cookie with every API call and Django's CSRF protection works unchanged. A separate address
    would need cross-origin rules plus cross-site cookies or sign-in tokens.
11. **Frontend framework: React, in TypeScript, built with Vite** (owner, 2026-11-24), over Svelte: more mature
    component kits, date and schedule pickers and form libraries, and Claude's experience. Svelte's shorter, more
    readable code mattered less since Claude is the one reading it.
12. **Navigation: React Router; data: TanStack Query** (owner, 2026-11-24). Data loads one way only, through TanStack
    Query, with one fixed rule after any change: refresh everything currently shown (decision 8's safeguard). The
    API client, typed functions and typed TanStack Query calls, is generated from Django Ninja's API description
    (owner, 2026-11-24).
13. **Styling: shadcn/ui on Tailwind CSS** (owner, 2026-11-24), over Mantine, MUI and React Aria. Its components are
    copied into our code, so every one can be restyled; Radix underneath handles keyboard, screen-reader and phone
    behaviour; theming is CSS variables, which suits the company's logo and colours (R8.1).
14. **The frontend is built on release, in GitHub Actions, and attached to the release; the image gets it from there**
    (owner, 2026-11-24), not built on the Coolify server, where a Vite build would compete with the live app for
    memory during deploys. `release-and-pin` watches the whole release run (`gh run watch`), so the pin waits for
    the build, and a failed build blocks it. Not bundled into the wheel (owner, 2026-11-24): that needed devkit
    changes at both ends (a pre-build step in the release template, and installing from SFTPyPI in the image).
15. **Background work: one worker process beside the web server** (owner, 2026-11-24). It runs only our code: the
    scheduler, Zoho inbox polling, and dispatching events. Each automation run gets its own short-lived child
    process with a time limit, so a hung run is killed and logged as failed and a crash ends only that run; a cap
    (2 to start) limits how many run at once.
16. **devkit-container supervises the worker** (owner, 2026-11-24), for its alerting and tested supervision: a new
    `[tool.docker]` setting starts the worker as the non-root user beside the app and restarts it with back-off when
    it exits, without ending the run (unlike `daemons`, which run as root and end the run on any exit). One service
    and one image build; the existing signal forwarding, reaping, stop grace and healthchecks.io `/fail` alerts apply.
    Needs a devkit-container PR and release before the first deploy, not before development; merging it needs the
    owner's go-ahead on that PR.
17. **Photos are stored in Postgres** (owner, 2026-11-24), with a storage upgrade on the server, so one backup covers
    everything; external buckets (Cloudflare R2, Backblaze B2) were the alternative. Claude's calls: photos go through
    Django's storage interface, so moving them later is a settings change plus a one-time copy; the phone shrinks
    each photo before upload, the server re-encodes every image (enforcing the size, rejecting non-images, stripping
    location data) and every upload has a hard size cap, so storage grows with the number of photos, not with
    carelessness.
18. **Project layout** (owner, 2026-11-24; `datasources` added 2026-11-30): one Python package,
    `src/ticketing_system/`, holding the Django project (`settings.py`, `urls.py`, `api.py` joining each app's API
    routes, and `__main__.py`, which applies migrations and then runs the web server or the worker) and five apps:
    `accounts` (people, roles, teams, account modes, sign-in pages), `tasks` (projects, tasks and steps, checklists,
    comments, photos, history, templates, repeats), `automations` (the engine, the editor's file format and its `ast`
    check, Python imports, the scheduler), `datasources` (every data source, the Zoho inbox included; decision 21)
    and `mail` (outgoing email). The React app is in `frontend/`, with the mode definitions in `frontend/src/modes/`,
    since a mode only changes the interface and the server only records each account's mode. Server tests in
    `tests/`, Playwright in `tests/e2e/`.
19. **Tooling** (Claude's calls, approved by the owner, 2026-11-24): Django 6.1 (Python 3.14 and 3.15); gunicorn with
    threads, for low memory; npm; ESLint and Prettier with React's hooks rules; pytest-django; Vitest only where
    the frontend has logic worth testing alone; the Postgres user renamed from `odoo` to `ticketing`; the Odoo code
    removed in the change that adds the skeleton.
20. **Non-photo attachments** (Claude's proposal, approved by the owner, 2026-11-24; R2.8): any file type, each with
    a hard size cap (about 10 MB to start), stored like photos; only images are re-encoded. The cap and any refused
    types are learned from use (R12 item 7).
21. **Data sources** (owner's design, with Claude's refinements, approved by the owner, 2026-11-30; part of the
    automation design): a data source is somewhere a value comes from, and templates read named values from them.
    Each template has two of its own: its input fields, and live-state inputs (a value a task asks for before it can
    be completed, such as an install date). Every way a template starts fills its input fields: typed by a person,
    prefilled for a schedule, or taken from the firing event's data (an email's sender, subject and body), so one
    template can start several ways. A value read from a source stays linked for the run: when it changes, the
    attribute changes and dates counted from it move; input fields stay editable during the run. Computation belongs
    to the source, across the boundary, which may compute a value afresh each time it's read (owner's amendment);
    a template only takes an attribute plus or minus a fixed offset. Stores, people and teams are data sources too.
    Each source is one module in the app, written against a small fixed interface and added by release, never
    imported live (R10.7); its settings (credentials, which inbox) are data administrators set. Store shipment dates
    (R2.15) come from a source added after the first release.

## Open

1. **Automation design** (R4.5): its own discussion, under the owner's criteria. Data sources are settled (decision
   21); the rest is in discussion, recorded below.
2. `aeth_ext` in the app process (alerts, central logging, healthchecks.io ping).
3. Coolify server upgrade: currently 2 GB with heavy swap use; storage needs room for photos (decision 17).
4. **Python 3.15 port** (owner interested, for PEP 810 lazy imports; not now). 3.15.0 shipped 2026-10-09; uv publishes
   a `python3.15-trixie-slim` image; devkit-container's template hard-codes the 3.14 base image.

## Automation design: in discussion

Nothing here is settled until the owner approves it; approved parts move to Settled. **(owner)** marks the owner's
proposals, **(Claude)** Claude's proposals awaiting approval, and **(Claude, challenge)** Claude's argument against an
owner proposal, which the owner asked for on 2026-12-01.

### Terms and parts

1. An event is an attribute changing or a compound returning true. Buttons and input fields are data sources too,
   very simple ones: a button's value changes when it's pressed, an input field's when a different value is saved.
   **(owner, 2026-12-02)**
2. An event only wakes: it carries no value, and the run fetches whatever it needs. A compound returns a bool, and true
   wakes. What a template wakes on is handled entirely outside it. **(owner, 2026-12-02)**
3. An automation is one Python function: stateless, it never wakes. It can run several ways, each with its own role
   and no overlap, so a given job has one correct way to automate it. **(owner, 2026-12-01 and 2026-12-02)**
4. A template is its static parts (declared attributes, creation table, binding register), a constructor, a wake body
   and its runs' state. Templates are always what fires; a run's tasks hold its live state; the template owns time.
   **(owner, 2026-11-30 to 2026-12-02)**
5. The constructor runs once, at creation: it builds the run's subtasks, lists and the rest, and is what the builder
   mainly constructs. It can add bindings to the run's register, so binding can be conditional. **(owner, 2026-12-02)**
6. The wake body runs on each wake and handles everything else; creation runs the constructor, then the body once.
   **(owner, 2026-12-02)** Proposed: drop it. **(Claude, challenge)** It and the register both react to a wake with no
   separate role ("when the install date is set, email the district manager" fits either), and it's where side effects
   repeat: a body's "if approved, reset passwords" resets them again whenever the last working day is corrected, and a
   body that creates a missing task recreates one a manager deleted. Every example works with the constructor, the
   creation table and bindings; something that should re-check on several changes binds to each of them. Dropping it
   retires item 22's wake on all declared attributes.
7. The binding register: static entries, each binding an automation to an event; a bound automation runs on its event
   without the body. The constructor can add entries; decorators on template methods add them as syntactic sugar. A
   subtemplate can be bound the same way, its runs handled by the system. **(owner, 2026-12-02)**
8. The creation table: the events that create a run of the template. **(owner, 2026-12-02)** It replaces Claude's list
   of what starts a template.
9. Recurring work has two ways: a new run each time (a cron in the creation table) or a cron binding in a run that
   never ends. Proposed roles: work that recurs as its own unit is a new run each time (weekly lists; the daily summary
   email, whose constructor calls the automation); a binding is for something during one run's life (the check-in at
   the expected arrival); every run ends. **(Claude, challenge)**
10. A source that delivers occurrences (an inbox, a form, NinjaOne opening an alert) fires one event per occurrence,
    and a creation event hands that occurrence's data to the new run's input fields (decision 21). Otherwise two emails
    arriving together could change "latest email" once and make one ticket. Wakes on running runs carry nothing (item
    2). **(Claude)**
11. A binding's parameter can be a run's attribute plus or minus an offset ("3 days before the opening date"); the
    engine re-binds it when the attribute changes, as due dates and reminders follow theirs. Otherwise each such
    binding needs a second binding to redo it when the date moves. **(Claude)**
12. An automation run for a run can read its values and change its tasks. **(Claude)**

### Templates

13. A template declares named attributes and where each is filled from (decision 21); its tasks' due dates and
    reminders are an attribute plus or minus an offset. **(owner, 2026-11-30)**
14. Attributes are declared by dot access on the source's Python object, not as strings, for editor support and
    documentation. **(owner leaning, 2026-12-01)** It works like a Django model field: on the class it names the
    attribute, on a run it's the value. **(Claude)**
15. A one-off task runs a built-in single-task template, so timing has one home. **(Claude)**
16. Attributes hold any value, not only dates: the store, the manager being terminated. **(Claude)**
17. A task date changed by hand stops following its attribute, and shows that it has. **(Claude)**
18. Subtasks counted from a date not yet set (the install date) have no due date until it's set; the step that sets it
    is counted from a known date, so it can't slip. **(Claude)**
19. Runs keep the template version they started with. An administrator can move a run to the latest version, so a fix
    can reach a months-long store opening; the move is refused when that version drops or retypes an attribute the
    run uses. **(Claude)**
20. Values are passed to automations explicitly (`notify(run.store.manager, ...)`); the editor may suggest an
    attribute with a matching name, but writes the choice into the file. **(Claude)**
21. Reminders (R3.1, R3.3 to R3.5) are task settings, like a due date: who, when (R3.7's three timings), daily nagging
    and escalation, with defaults per template. The engine schedules them; bindings never send reminders.
    **(Claude)**

### Execution

22. A run claims specific values from data sources, not whole sources; an event on a claimed value wakes the run.
    **(owner, 2026-11-30)** A run wakes on all its declared attributes by default; a template can opt any out.
    **(owner, 2026-12-01)**
23. Compounds: a set of data source attributes plus a Python function returning whether to wake. Never built from
    attributes unique to a template or run. **(owner, 2026-12-01 and 2026-12-02)**
24. Compounds are matched and batched: the same compound is called once and its result used by every run that
    declared it. The same compound means the same set of attribute names, compound function and extra parameters;
    declaration order is irrelevant. **(owner, 2026-12-01)** Attributes are always declared prefixed with their
    source: `datasource.attribute`. **(owner, confirmed 2026-12-01)**
25. A compound function gets its attributes by name, sees only them and depends only on them, so it's evaluated
    without loading a run and never calls out. **(Claude)**
26. The scheduler implements the data source protocol. **(owner, 2026-11-30)** Scheduled wakes are compounds, with no
    separate request interface: the prebuilt cron compound takes the scheduler's ticks as inputs, its cron string
    saved as a parameter at declaration. **(owner, 2026-12-01 and 2026-12-02)** The scheduler sets a timer for its own
    compounds' next match rather than running them each tick; builders still see a compound. **(Claude)**
27. The compounds' input: one attribute, `scheduler.now`, in place of the five ticks. With the ticks, declaring one on
    its own (`scheduler.day`) is a second way to wake daily beside a daily cron, and at midnight on the 1st four ticks
    change at once. If the ticks stay, they're usable only inside compounds, and ticks that change together reach a
    compound as one change. **(Claude, challenge; the owner kept the ticks on 2026-12-02 and asked for a better
    suggestion)**
28. A template can read an attribute without declaring it, and never wakes on it. **(owner, 2026-12-01)** Such reads
    are fresh from the source; declared values are read from the run's stored copy, updated when the source reports a
    change. **(Claude)**
29. Moving a due date, through its attribute or by hand, is an attribute change, so an event anything can bind to;
    reminders follow their date by themselves. **(owner raised, 2026-12-01; Claude)**
30. Every source lists the attributes it offers; returns a value when read, computing it then if it wants; accepts a
    run's claim and reports each change, however it learns of it (webhook, polling, timer); drops the claim when the
    run finishes. **(Claude)**
31. One wake at a time per run, in order. A run its own automations keep waking (over about 30 times a minute) is
    paused and flagged to an administrator. **(Claude)**
32. `datasources/` holds the protocol, the registry and standalone sources (the Zoho inbox; later NinjaOne, carriers,
    shipments). Any app can implement the protocol in its own `datasources.py`, found at start-up the way Django finds
    `admin.py`: the scheduler in `automations/`, people and teams in `accounts/`, task states in `tasks/`. The owner
    raised that built-in systems like the scheduler implement the protocol without living in `datasources/`. Amends
    decisions 18 and 21. **(Claude)**
33. Prebuilt compounds are Python, with their evaluation time logged; one moves to Rust only if that log shows it
    matters. The owner asked whether they should be Rust: the boundary costs well under a microsecond a call, but the
    work is microseconds too, and a compiled extension adds a Rust toolchain and per-platform wheels to every build.
    **(Claude)**

### Examples (R4.5 item 7)

34. A termination's approval is completing a task assigned to the approver: the button is that task's completion, or
    an event fired when the relevant part of it is completed. **(owner, 2026-12-02, agreeing with Claude's task)** A
    refusal cancels the ticket. **(Claude)**
35. Outgoing automations (password resets) are advanced Python, one per outside system, written by Claude (R4.3);
    credentials live in administrator-only settings, never in files. **(Claude)**
36. First-release data sources: the Zoho inbox, people, teams, stores, and each template's own two. NinjaOne,
    shipments, and the termination form if it stays outside this system, come later. **(Claude)**

### Open questions

37. How is a value that belongs to one record (a store's opening date, a person's manager) declared? Claude assumed one
    `stores` source holding every store, so `stores.opening_date` alone doesn't say which store; the owner said that
    assumes how store data is accessed. Claude's guess at the owner's reading: each store is its own source object, so
    `store.opening_date` names the store and compound identity needs nothing more.
38. Is the termination form outside this system today, and who fills it in?
39. Which accounts does approving a termination reset (the manager's own, the store's shared logins), in which
    systems?
40. Can a termination be refused?
41. In the store opening, which pieces' completion should start something, and what?
42. Not yet discussed: the editor's Python file format and its `ast`-checkable structure; which imports advanced
    automations get.
