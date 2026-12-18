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

Nothing here is settled until the owner approves it. Approved parts are marked so in place, since they lean on parts
still open, and move to Settled when the design is compiled. **(owner)** marks the owner's
proposals, **(Claude)** Claude's proposals awaiting approval, and **(Claude, challenge)** Claude's argument against an
owner proposal, which the owner asked for on 2026-12-01.

### Terms and parts

1. An event is an attribute changing or a compound returning true. Buttons and input fields are data sources too,
   very simple ones: a button's value changes when it's pressed, an input field's when a different value is saved.
   **(owner, 2026-12-02)**
2. An event only wakes: it carries no value, and the run fetches whatever it needs. A compound returns a bool, and true
   wakes. What a template wakes on is handled entirely outside it. **(owner, 2026-12-02)**
3. An automation is one Python function: stateless, it never wakes. It can run several ways, each with its own role
   and no overlap, so a given job has one correct way to automate it. The one-way rule is strict for what the builder
   makes; for advanced templates and automations, written as code, it's a guiding star (R4.5 item 1). **(owner,
   2026-12-01 and 2026-12-02)**
4. A template is its static parts (declared attributes, creation table, binding register), a constructor, a wake body
   and its runs' state. Templates are always what fires; a run's tasks hold its live state; the template owns time.
   **(owner, 2026-11-30 to 2026-12-02)**
5. The constructor runs once, at creation: it builds the run's subtasks, lists and the rest, and is what the builder
   mainly constructs. It can add bindings to the run's register, so binding can be conditional. **(owner, 2026-12-02)**
   It also decides whether to create: returning the template instance (`self`) creates the run, and whatever called
   it then reads everything from that instance. The contract: once a constructor returns `self`, nothing errors; an
   error after that is the engine breaking its own protocol, never bad input, and is reported as that. **(owner,
   2026-12-02)** Keeping it is discipline, not a design decision: what the scaffolding creates before the constructor
   runs is no problem; what the constructor creates is a matter of programming discipline, which the builder always
   follows; what the scaffolding creates after it needs its checks specially handled. **(owner, 2026-12-07)** This
   withdraws Claude's checking each thing as it's made as a decision. Declining is an explicit return value, and
   `None` is an error, since it's what a forgotten `return self` gives. **(Claude; owner approved, confirmed
   2026-12-11)** Saving the run, its claims and
   its item in one transaction is implementation (`transaction.atomic`), not a decision. **(Claude, 2026-12-07)**
   Declining returns a sentinel, probably carrying a reason: `Decline("not a termination")`. **(owner leaning,
   2026-12-04)** The reason is logged with the item, so an administrator can see why it created nothing; it's one log
   line. **(Claude; owner approved if cheap, 2026-12-07)** The contract covers creating the run; the body's first run
   after it is an ordinary wake. **(Claude; owner approved, 2026-12-07)** The constructor splits into two phases,
   before and after a person fills the input fields (item 7). Both always run, and construction completes only
   after the second; `Template`'s own return `self`, so a template can omit either. **(owner, 2026-12-17)**
6. The wake body runs on every declared wake event, for what must be recomputed on any of them, with minimal
   boilerplate for simple templates; creation runs the constructor, then the body once. **(owner, 2026-12-02)** In the
   builder, the body only sets things (the run's values; its tasks' dates, assignees and states), so running it again
   changes nothing; anything done once per event (sending, creating tasks, calling an automation, starting a
   subtemplate) is a binding. That keeps the two roles apart and repeated side effects out of the builder. A task
   field a person changes by hand stops being set by the body, and shows that it has (as item 16 does for dates).
   **(Claude)** Restated 2026-12-11 for later decisions: "a binding" here is an automation bound to its event (item
   7). The body's run count is now unpredictable: it runs on any of its wakes, unrelated ones included, and cooldowns
   and collapsing (items 21 and 32) merge several events into one run, so a send in the body would fire on the wrong
   events and an unknowable number of times. Item 32's loops ending on their own also relies on set-only bodies.
   **(Claude)** Things that run once can be done in the body; that's why wake criteria can be set on the template
   itself. A template with one job and a simple wake criterion, one real branch of execution, is far easier to read
   with them in its body. One complicated enough to perform several actions on several criteria should defer them to
   automations the constructor binds to those criteria. These are guidelines, not rules, and real templates will
   fall into both buckets. **(owner, 2026-12-11)** This withdraws Claude's rule. For the builder, which bucket a
   template falls in is the builder's choice, not the user's, decided at build time like item 9. A body that acts
   and also changes an attribute it wakes on runs once more and acts twice, so a simple template keeps the two
   apart. **(Claude)** Self-waking is blocked instead (item 32). **(owner, 2026-12-11)** The owner asked what
   body-set fields are, and how they differ from attributes on the template's own data source (2026-12-11). They
   don't: a run's tasks hold its live state (item 4), so a task's due
   date is an attribute of the template's data source. What was meant is a derived attribute, one the template keeps
   computed from another (a subtask due three days after the install date, item 12). Options for a derived attribute
   a person changes by hand: (1) the template always wins, and a hand change is overwritten when the attribute is
   next recomputed; (2) a hand change holds until the attribute it's derived from next changes; (3) a hand change
   detaches it for good, marked as such, with a way to make it follow again. Proposed: (3). **(Claude; owner
   approved, 2026-12-11)** This covers item 16's dates. A change's origin (item 32) tells a hand change apart: it
   names the person who made it through the interface. **(Claude; settled by item 32, 2026-12-11)**
7. The binding register: static entries, each binding an automation to an event; a bound automation runs on its event
   without the body. The constructor can add entries; decorators on template methods add them as syntactic sugar. A
   subtemplate can be bound the same way, its runs handled by the system. **(owner, 2026-12-02)** A binding's event
   runs only that binding; an event both declared and bound runs both. **(Claude)** Wakes and creations are bindings
   too: a binding ties an event to the body (a wake), the constructor (a creation), or an automation. **(owner,
   2026-12-10)** So the creation table (item 8) and the wake declarations (item 21) are a template's creation and
   wake bindings. A template's own creation bindings are static, since no run of it exists yet; a parent binding a
   subtemplate is a creation binding in the parent's register, static or added by a run. **(Claude; consequence,
   2026-12-16)** Needs discussion to fit everything else; the owner asked for the current shape (2026-12-16), then
   for it in code (2026-12-17). Claude's first sketch declared each child as a named slot on the parent's class
   (`pos = Subtemplate(PosBuild, store=store)`), starting at most one child, its fills written there. **(Claude)**
   Every template has `parent` (its parent, or `None`), `parents` (a tuple of its ancestors in the direct line,
   never siblings, or `None`; one parent gives a tuple of one) and `children` (a list, since a run can start a
   child during the run as well as at creation). They hold live instances, not the original objects, and exist
   only to reach the attributes of the private data sources of the templates in the family. **(owner, 2026-12-17)**
   Subtemplates can also be declared as classes nested in the parent's class body, bound with a decorator as
   automations are; to settle: how a child's inputs bind to the parent's attributes, and whether a child ever needs
   a run's values to fill its fields. **(owner, 2026-12-17)** Claude's second sketch: a nested child reads its
   parent through an imported `parent` reference instead of having inputs; a template from elsewhere gets fills at
   its binding (`child(PosBuild, store=store)`); each firing of a child binding starts another child; family
   attributes are read only. **(Claude)** The owner's answers (2026-12-17):
   1. `children` is a class variable on `Template`, declared as `wakes = [Template.children.state]`: a placeholder
      for the state of children not yet defined.
   2. Type parameters can type `parent`: on a nested subtemplate, its parent; on a reusable one, narrowed to a
      subclass of an existing `Template` subclass, a family of template types.
   3. Input fields are only for values a person fills in a field when creating a run; anything else is queried
      from a data source. So a subtemplate never needs inputs filled from its parent's attributes: it queries them,
      nothing passed. Inputs a subtemplate declares are read by its parent and asked as extra fields on the form
      when a person creates a run.
   4. The constructor splits into two phases: one that completes before input fields are shown to a person creating
      a run, one after. An omitted phase returns `self` by default. Subtemplates varying on values computed in the
      constructor can then still ask for inputs, and those varying on the person's inputs don't hold up the first
      phase. The first phase can't declare children relying on the value of a parent's declared input; the second
      can't declare children that declare inputs of their own.
   5. A template's inputs can be filled with non-input attributes, which suppresses those inputs, their values being
      provided; so a reusable template that declares inputs can be a subtemplate in the second phase, as long as all
      its inputs are provided.
   6. A child is never recreated: closing and reopening a task or ticket never starts a child again. The sketch's
      POS build would start at the store opening's creation; waiting for the delivery is pointless.
   7. Family attributes are read only (approved). A child saves what its parent needs to an attribute of its own;
      the parent wakes on that attribute and makes the write itself.

   The owner's second answers (2026-12-17):

   8. Templates support composition by inheritance: a prebuilt mixin such as `WantsStore`, a `Template` subclass
      declaring a store input and the handlers it needs, completely handles what a template taking a store needs,
      added by listing it among a template's bases. Mixins adding constructor steps need constructor extension of
      our own, so they can register their steps into the constructor process.
   9. A parent's and a child's types are declared separately, since they rarely share a base beyond `Template`.
   10. Claude's: a template whose parent type leaves out `None` never runs alone, so it isn't offered under "New
       from template", and a child's parent type is checked when its parent is published. Approved.
   11. The constructor phases need names making clear they're the template's constructors.
   12. A child's inputs are filled only by code filling them in the second phase; one left unfilled is an exception
       that fails the creation. So is a first-phase fill from an attribute declared as one of the parent's inputs.
   13. Claude's: children started in the constructor are created with their parent in one transaction, and a
       decline anywhere declines the whole creation. Approved.
   14. A child started in the wake body isn't capped at one.
   15. Templates are shaped to fit the rules: the store opening declares the POS build's ready-by date itself and
       passes it down, or the POS build doesn't declare a store and queries its parent's. Claude's first-phase fill
       linking to a parent's input, resolved after the form, is kept.
   16. Construction completes only when both phases have run, and both always run: the first builds the form, the
       second finishes the construction. `Template` defines both as returning `self`, so a template can omit
       either.

   Claude's sketch, reshaped again:

   ```python
   class WantsStore(Template):  # a prebuilt mixin
       store = Input(Store)

       @constructor_step("after_inputs")
       def refuse_closed_store(self) -> Self | Decline:
           if self.store.closed:
               return Decline("This store is closed.")
           return self


   class PosBuild(WantsStore):  # reusable: runs alone, or under any parent with a store
       ready_by = Input(date)

       @family
       def parent(self) -> WantsStore | None: ...


   class StoreOpening(WantsStore):
       install_date = LiveInput(date)
       pos_ready_by = Input(date)

       wakes = [Template.children.state]

       class SignageOrder(Template):
           sign_text = Input(str)  # asked on the store opening's form

           @family
           def parent(self) -> StoreOpening: ...

           def construct_after_inputs(self) -> Self | Decline:
               self.add_task("Order the signs", due=Template.parent.store.opening_date - timedelta(days=30))
               return self

       class RegisterSetup(Template):
           register = Input(Register)  # always filled by the parent

           @family
           def parent(self) -> StoreOpening: ...

       @on(install_date > WantsStore.store.opening_date)
       class LateInstall(Template):
           @family
           def parent(self) -> StoreOpening: ...

       @family
       def children(self) -> tuple[SignageOrder | RegisterSetup | LateInstall | PosBuild, ...]: ...

       def construct_before_inputs(self) -> Self | Decline:
           self.start(self.SignageOrder)
           return self

       def construct_after_inputs(self) -> Self | Decline:
           self.start(PosBuild, store=self.store, ready_by=StoreOpening.pos_ready_by)
           for register in self.store.registers:
               self.start(self.RegisterSetup, register=register)
           return self
   ```

   17. A subtemplate is any published template whose runs another run starts, as its children. Subtasks are a run's
       own tasks; a piece with its own logic, wakes, or use elsewhere (a POS build, used by the store opening and by
       a replacement ticket) is a subtemplate instead.
   18. A mixin (8) is a `Template` subclass made to be inherited. It doubles as a parent type: a parent declared as
       `WantsStore | None` accepts any parent with a store. Prebuilt mixins are repository code added by release,
       as data sources are (decision 21), so a change to one reaches open runs on deploy, as scaffolding changes do
       (item 18). Mixins written in the editor wait until one is wanted.
   19. `@constructor_step("before_inputs")` or `("after_inputs")` on a method registers it as a step of that phase.
       Each phase runs every base's steps, the most basic class's first (reverse method resolution order), then
       the template's own phase method; the first decline stops the creation. Registering avoids `super()` chains,
       which a forgotten call breaks silently. A subclass replaces a step by defining a method of the same name;
       two unrelated bases defining one step name is an error at publish, since Python would silently keep one.
       Registering steps, their order and the first decline stopping the creation: approved. **(owner,
       2026-12-18)**
   20. Every class-level declaration merges with the bases': attributes, `wakes`, `bindings`, the creation table,
       nested subtemplates. So a class's own `wakes = [...]` adds to its bases' instead of replacing them, unlike a
       plain class attribute, and a template subclassing a published one is created by the same events. Two bases
       declaring one attribute name differently is an error at publish.
   21. Typing (9). Type parameters don't fit, checked with pyright 1.1.414. A plain mixin subclasses bare
       `Template`, fixing its parameters at their defaults, so `class PosBuild(WantsStore, Template[WantsStore |
       None])` silently loses the argument, or is rejected for incompatible bases, unless every mixin is generic
       and passes the parameters through. And a parent can't name its nested children in its own bases: "Class
       definition for StoreOpening depends on itself", through a type alias too. Claude next proposed annotations
       (`parent: StoreOpening`). **(Claude)** Won't pyright complain about an incompatible override? **(owner,
       2026-12-18)** It does, except over `Any`: pyright rejects narrowing a mutable attribute ("Variable is
       mutable so its type is invariant"), so the annotations passed only by `Template` typing the three as `Any`,
       a template couldn't narrow what a base already narrowed, and `parent: int` passed. Proposed instead: the
       family attributes are an engine descriptor, read only and covariant in its type, used as a decorator on a
       stub whose return annotation declares the type, `@family` over `def parent(self) -> StoreOpening: ...`.
       Checked with pyright 1.1.414: `Template` declares real types (`Template | None`, a tuple of templates); a
       template narrows them and its subclass narrows them again; `-> int` is rejected as an incompatible
       override; a nested class names its parent unquoted, Python 3.14 evaluating annotations lazily; on the class
       the descriptor gives the placeholder (`Template.children.state`). At runtime the engine reads the stub's
       return annotation, which the publish check (10) checks. Three lines a declaration instead of one; PEP 767's
       one-line `ReadOnly` annotations would do, but pyright 1.1.414 rejects them on class attributes. **(Claude)**
       `children` is a list at runtime only so children can be added and removed during the run; the owner almost
       suggests a descriptor returning a computed tuple on every read, effectively copy-on-read. **(owner leaning,
       2026-12-18)** The descriptor above gives that: reading `children` returns a fresh tuple of the engine's own
       list, read only at runtime too, and typed as a tuple like `parents`; a tuple read before `self.start(...)`
       doesn't hold the new child. **(Claude)**
   22. The phases are `construct_before_inputs` and `construct_after_inputs` (11). A step names its phase in
       `@constructor_step(...)`, a typo caught by the type checker.
   23. A fill passes a value or a reference. `self.store` in a method is the store itself: copied into the child
       when it starts, and fixed. `StoreOpening.pos_ready_by`, the attribute named on the class (item 13), is a
       reference: the child's input reads the parent's attribute and follows it, as any value read from a source
       does (decision 21), so editing the opening's date moves the POS build's. A reference is also how a
       first-phase fill names a parent input that has no value yet (15); reading that value in the first phase is
       barred.
   24. A child starts through `self.start(...)`, in either phase, the wake body or a bound automation, or through a
       binding: `@on(...)` on a nested class, a registry entry for one from elsewhere, or `self.bind(...)` in the
       constructor. A binding starts at most one child, ever, so reopening never recreates it (6); an event-started
       child is one that may never be needed (an install slipping past the opening). `self.start(...)` isn't
       capped (14), so a body starting children guards its own repeats, since the body runs on every wake (item 6).
   25. A child started during the run has no form, so, as in the second phase, every input must be filled; one left
       unfilled is an exception (12).
   26. Created by hand: the first phase runs in the worker (item 32) and builds the form: the template's own inputs,
       then, for each child its first phase started, a section with that child's unfilled inputs, the child's own
       first phase run to add its children's. Submitting runs the second phases. Created by a schedule or a queue,
       both phases run back to back, and decision 21's prefill covers the whole form, children's sections included;
       a field left unfilled fails that creation and alerts an administrator (12).
   27. Children started in the constructor are created with their parent, in its transaction (13); a decline's
       reason is shown to the person or logged. Children started later are separate creations, a decline logged
       with the parent.
   28. `bindings` maps each target to its declarations, in the mapping-or-list form of `wakes` (item 21); `@on(...)`
       adds a method's or nested class's entry. The register's shape is Claude's call, not settled before.
   29. A replay plays `children` back like any attribute and starts nothing (item 18, amendment 2). A migration's
       constructor rerun is matched to the children the original constructor started, by template and fills in
       order; starts left over show in the preview and are made when it's applied, as a fix adding a subtask adds
       it to open runs (amendment 1).
   30. A child reads its parent directly, so it relies on it: archiving a parent archives its open children (item
       35).
   31. Calls: `parents` runs nearest first, so `parents[0]` is `parent`; `children` is an empty tuple, not `None`,
       without children, and only starting a child adds to it.
   32. Both phases always run (16). The process that ran the first phase is gone at submit (item 32), so Claude
       proposed rerunning it then. **(Claude)** No: we design the split, so nothing is redone. What the first phase
       returns matters only as the carrier of what's needed from it: it's serialized (a repr or another helper
       that serializes and deserializes the template object) and kept in the ephemeral memory of the page holding
       the form; a form never completed needs none of it. Rerunning is out because the first phase may still do
       things that mustn't happen twice. It still returns `self`, since a template without inputs defines only the
       first phase and returns `self` to complete the construction. **(owner, 2026-12-18)** That page is in the
       person's browser, which the server can't trust (decision 3), so what comes back at submit may be altered:
       computed values, children, fills, the template itself; pickled, loading it would run code of the sender's
       choosing. Proposed: plain data (JSON) signed by the server with Django's `signing` (`dumps` and `loads`,
       keyed by `SECRET_KEY`), which refuses an altered copy with `BadSignature`. Signed isn't hidden: the person
       can decode it, so a first phase holding something they mustn't see keeps it server-side, under a token the
       page holds. The state names the template version, so the second phase runs the version the first did, even
       if a new one is published meanwhile. **(Claude)**
   33. Claude asked whether 12 or 15 held. **(Claude)** 15 is an exception to 12. **(owner, 2026-12-18)** So a
       first-phase fill names a parent's input only as a reference (23); using its value there is the exception.
   34. Open: a reusable child starts on its template's latest published version, as a scheduled run does (item 9).
       So publishing a version that drops or retypes an input field a published parent fills, or adds a required
       one, is refused, naming those parents; otherwise a child's creation fails after its parent returned `self`.
       Alternative: the parent pins the child's version, keeping fixes from new children until it's republished.
   35. Open: whether a parent can close while children are open: (1) it waits until they finish; (2) closing it
       cancels them; (3) they carry on alone. Proposed: (1), as default behaviour a template can override, like item
       35's archiving.

   **(Claude)**
8. The creation table: the events that create a run of the template. **(owner, 2026-12-02)** It replaces Claude's list
   of what starts a template.
9. Recurring work can be built two ways. The daily summary email: (a) a daily cron in a template's creation table, so
   each morning a new run sends it from its constructor and ends; or (b) one run, created once, whose constructor
   binds the automation to a daily cron, and which never finishes so the binding keeps firing. Both stay open to
   advanced templates; which one the builder uses is an implementation detail, decided at build time unless it
   carries a tradeoff. **(owner, 2026-12-02)** One it carries: a run keeps its template version (item 18), so with
   (b) a fix to the summary waits for an administrator to move the run, while with (a) the next day's run has it.
   **(Claude)** Not a tradeoff, since one is clearly correct. **(owner, 2026-12-04)** Read as (a), so the builder
   uses (a). **(Claude; owner confirmed (a), 2026-12-16)**
10. Queue attributes, for things that arrive as separate items (emails, form submissions): every template or compound
    that declares one gets its own queue, and each new item is added to every queue; a full queue drops its oldest
    item. A custom queue object can share one stored item across the queues and copy it on pop, to save memory.
    **(owner, 2026-12-02)** A non-empty queue keeps waking its subscriber until it's empty, and the subscriber reads
    its own queue. A template that binds a queue anywhere runs its constructor behind a lock of its own, so creations
    can't race. **(owner, 2026-12-02)** This withdraws Claude's one event per occurrence. Claude's amendments:
    1. Stored in Postgres, not memory: one table of items per queue attribute, plus each subscriber's read position.
       In-memory queues lose unread items on every deploy and crash, and items arrive in several processes (forms and
       buttons in the web server, the inbox in the worker, templates in child processes) that share Postgres, not
       memory. Each subscriber still gets every item, nothing is copied, and Postgres does the locking.
       Since then (2026-12-11): a pop committing with the wake's changes (amendment 5, approved) is only possible
       when the queue and the run's changes share one database transaction, and the owner expects most sources to go
       through the database. Rows are shared by design, so the memory-saving queue object isn't needed. **(owner
       approved; recorded 2026-12-11)**
    2. Never drop items: a subscriber falls far behind only when it's broken, and the items are then needed to replay
       once it's fixed. Past a limit an administrator is alerted; items are trimmed once every subscriber has read
       them. Since then (2026-12-11): queues create runs, so a dropped item is a lost ticket, an email nobody sees;
       and a cooldown legitimately backs a queue up (item 21: 100 items take about 8 hours at 5 minutes). Trimming
       loses nothing, since the run created from an item keeps it (amendment 4). **(owner approved, 2026-12-11)**
       Items aren't kept forever: once every subscriber has consumed one successfully, it's pruned, all the more if
       items are pickled Python objects, which grow quickly. **(owner, 2026-12-11)** An item set aside after three
       failures (amendment 5) wasn't consumed successfully, so it stays until an administrator retries or discards
       it. **(Claude; owner approved, 2026-12-11)** Items wait across deploys (a backlog, or a broken subscriber
       whose fix is the deploy), and a pickled item may not load once its class has changed, failing the very replay
       it was kept for; stored as JSON, each source turning its item into plain data and back, it survives deploys
       and an administrator can read a set-aside one. Proposed: JSON. **(Claude)** No rule: how items are stored is
       the source author's choice, and a queue storing pickled objects handles that choice's consequences or accepts
       its dangers. **(owner, 2026-12-11)** This withdraws Claude's JSON.
    3. A constructor can decline an item (item 5). **(owner, 2026-12-02)** Only templates subscribe to queues, never
       compounds. **(Claude; owner approved, 2026-12-04)** A source declares each queue statically with a fixed
       filter, so it provides its queues pre-filtered and templates don't filter; a new filter is a new queue. A single
       inbox is almost certainly watched by one template. **(owner, 2026-12-04)** This replaces Claude's compound
       filter. The filter judges the item alone (a termination email?), a decline judges it against what exists (a
       termination already open for this person?), so the two don't overlap. Adding a filter is a code change to the
       source, not something the builder does. **(Claude; owner approved, 2026-12-07)**
    4. A queue in a creation table creates one run per item. The system, not the constructor, takes that item and
       stores it as the new run's own attribute, which the constructor reads; the event still carries nothing. A
       constructor that failed to take it would leave the queue non-empty and create runs endlessly, which the loop
       guard (item 32) never catches since each wake makes a new run. **(owner approved, 2026-12-02)** The item is
       saved to an attribute in the new run's live state, like any other (the due dates set at creation), and read
       from there. Queues are for creation; the only foreseen case of one waking an open run is a live view, where
       each wake would have to consume an item to drain the queue. **(owner, 2026-12-04)** Queue wakes on open runs
       are left out until a live view needs one. **(Claude; owner approved, 2026-12-07)** The template lock stays: a
       constructor checking whether a run already exists for this store or person would otherwise race another
       creation. This withdraws Claude's argument against the lock. **(Claude)**
    5. A pop commits with the wake's changes, so a crash mid-wake puts the item back. An item that fails three times
       in a row is set aside and an administrator alerted with it and the error; the queue carries on behind it.
       **(owner approved, 2026-12-02)**
11. An automation has the same context as the template that ran it, and reads and writes that template instance's
    attributes. **(owner, 2026-12-11)** This replaces Claude's reading its values and changing its tasks.

### Templates

12. A template declares named attributes and where each is filled from (decision 21); its tasks' due dates and
    reminders are an attribute plus or minus an offset. **(owner, 2026-11-30)**
13. Attributes are declared by dot access on the source's Python object, not as strings, for editor support and
    documentation. **(owner leaning, 2026-12-01)** It works like a Django model field: on the class it names the
    attribute, on a run it's the value. **(Claude)** Each record is its own source object, so `store.opening_date`
    names the store and compound identity needs nothing more. **(owner, confirming Claude's reading, 2026-12-02)**
    All of it approved. **(owner, confirmed 2026-12-11)**
14. A one-off task runs a built-in single-task template, so timing has one home. **(Claude)** The owner asked what
    makes a task one-off and where the choice is made (2026-12-11). A one-off task is one a person makes with "New
    task" rather than "New from template" (an inbox's tasks come from the template watching it); nobody picks the
    built-in template, it's what "New task" means. It exists because templates are always what fires (item 4), and a
    hand-made task's reminders fire too. If reminders are task settings the engine schedules (item 20), a hand-made
    task needs no template and this is withdrawn, so it's decided with item 20. **(Claude)** Approved: making plain
    tasks runs of a built-in template centralizes their functionality, even with reminders as task settings.
    **(owner, 2026-12-11)** R3.2 lets a plain task repeat on a schedule, but a template's own creation bindings are
    static (item 7), so the built-in template can't hold one per task. Options: (1) "make this repeat" saves the task
    as a small template of its own, with a cron in its creation table (item 9); (2) a repeat is a record of its own
    (the schedule plus the task's fields), and the built-in template's creation table binds one queue from a repeats
    source, which adds an item carrying those fields each time a repeat comes due. Proposed: (2), so plain tasks stay
    data rather than templates, and each repeat is still a new run (item 9). **(Claude)** A repeating task is just a
    template. There's a library of templates: saved snapshots of templates, not templates themselves, which can be
    loaded, edited and saved as a live template. It offers a simple one mirroring the built-in task template with a
    creation schedule. That's simpler and uses mechanisms already planned. **(owner, 2026-12-11)** This withdraws
    Claude's "make this repeat" and repeats source. R3.2 makes repeating optional per task, and R4.5 item 6 leans
    towards builders being administrators only, so repeating tasks would be too; to settle with permissions.
    **(Claude)** The plain builder is likely for managers and up; advanced templates are strictly administrators
    only. Managers might instead be limited to the library's templates, which would then need to define their own
    editors (the scheduled task's asking only for the schedule); not hard to add later, so deferred to after the
    first release. **(owner, 2026-12-11)** So repeating tasks are made by managers and up. **(Claude; consequence)**
15. Attributes hold any value, not only dates: the store, the manager being terminated. **(Claude; owner: already
    assumed, 2026-12-11)**
16. A task date changed by hand stops following its attribute, and shows that it has. **(Claude)** Generalized to
    every derived attribute, with a way to make it follow again (item 6). **(owner approved, 2026-12-11)**
17. Subtasks counted from a date not yet set (the install date) have no due date until it's set; the step that sets it
    is counted from a known date, so it can't slip. **(Claude; owner approved, 2026-12-11)**
18. Runs keep the template version they started with. An administrator can move a run to the latest version, so a fix
    can reach a months-long store opening; the move is refused when that version drops or retypes an attribute the
    run uses. **(Claude)** Restated 2026-12-11. Options: (1) every run always uses the latest version, a save that
    would drop or retype an attribute an open run holds being refused; (2) runs keep their version, and an
    administrator can move one run, or all open runs of a template, to the latest, with that same check; (3) runs
    keep their version and are never moved. The constructor already ran under the old version, so under (1) or (2)
    a new version's code meets tasks and bindings an older constructor built: a fix that adds a subtask doesn't add
    it to runs already open, and attributes the new version adds start unset, as a date not yet known does (item
    17). Proposed: (2), since a version change mid-run is then deliberate and checked, and a fix can still reach a
    months-long run. **(Claude)** A run records the changes made to it over its life, each atomic; that's probably
    how a run's live data is persisted anyway. Replaying them onto a fresh run is how a run migrates. Runs never
    migrate automatically: someone migrates them explicitly and can preview the result. Changes that wouldn't make a
    difference are replaced by later ones; all that matters is that a replay reaches the same final shape as the
    live run. Changes to the scaffolding or a data source are foundational and apply to everything on deploy, which
    is accepted, carefully; most such changes (bug fixes) should apply everywhere anyway. **(owner, 2026-12-11)** This
    settles (2) with replay as the mechanism, and the preview replaces the refusal check: it shows recorded changes
    the new version has no place for. Claude's amendments:
    1. Restoring and migrating are different replays. Restoring replays everything, reaching the identical shape.
       Migrating can't: replaying the old code's own writes (due dates from a wrong offset) restores the behaviour
       the migration is meant to fix. So a migration replays only changes from outside the run (people, sources,
       other runs, the scheduler's firings), told apart by their origin (item 32), through the new version's
       constructor and body, which recompute the rest. That also lets a fix that adds a subtask add it to open runs.
       **(owner approved, 2026-12-11)**
    2. A replay acts on nothing outside the run: no email, no outside system, no other run started, or a migration
       would resend everything the run ever sent (bodies can act, item 6). The preview is such a replay, shown as
       the difference from the live run. **(Claude)** A replay keeps what came from outside: a run built from an
       email reuses that email as its foundation. What fires once, off an event, doesn't run: restoring or
       migrating never runs the body, only creations and attribute assignments, writing data into the run's state,
       so nothing is ever sent. That assumes constructors never act (send an email), which is left to trust, not
       enforced, since only we work in this repo. **(owner, 2026-12-11)** So in a migration, values the body
       computes in code are unset until the run's next wake, which the preview shows; links like attribute plus
       offset (item 12) recompute during the replay. **(Claude)** Values the body computes are derived attributes,
       and the replay plays them back. **(owner, 2026-12-11)** Reading, to confirm: a migration skips only the
       constructor's own writes, which the new constructor makes again, and plays back everything else, derived
       values included; the new body recomputes those from the run's next wake. This narrows amendment 1.
       **(Claude; owner confirmed, 2026-12-11)**
    3. Each change records its time, and during a replay "now" is that time, so template code reads the time from
       its context, never the wall clock; otherwise "three days before install" replays differently. **(Claude)**
       False while one-time responses to events aren't replayed: "three days before install" is recomputed from
       whatever the replay sets the install date to, the same result unless the install date changed, which would
       mean the run's state wasn't saved properly. **(owner, 2026-12-11)** Withdrawn as stated. What's left is a
       constructor reading the clock (a weekly list created by cron, due "this Friday"): its writes are the run's
       own, so a migration doesn't replay them and recomputes them at migration time. Proposed: a replayed
       constructor gets the run's original creation time as "now". **(Claude; owner approved, 2026-12-11)**
    4. Compaction: a change is replaced only by a later change to the same attribute from the same origin with no
       wake between them, since those were merged into one wake anyway (items 21 and 32); a migration then sees
       the same outside history the run did. **(owner approved for now, 2026-12-11)** Correction: not only then;
       compaction also applies when no other attribute changed between the two changes, so a wake that fired but
       changed nothing can't block it. **(owner, 2026-12-15)**
    5. The interface lists tasks across runs ("mine, due this week"), which a log can't answer quickly, so current
       values also live in ordinary tables, written in the same transaction as the log; the log is the record and
       the source of replays. **(Claude)** Can the current values be pulled from the log itself, so a hand edit to a
       log entry changes them too and they never fall out of sync? **(owner, 2026-12-11)** Yes, two ways: (1) a
       database view over the log, always in sync with nothing to maintain, computing the latest values on every
       query, which is fine at this company's size; (2) tables kept by a database trigger on the log, in sync
       whoever edits it, and faster at scale. Queries read a view and a table alike, so (1) can become (2) later
       without changing them. Proposed: (1). Either way, editing the log by hand bypasses the engine: nothing
       wakes, and links don't recompute, so a change meant to have consequences is made through the interface, as
       a hand change. **(Claude)** The owner asked for the tradeoffs (2026-12-11). The view keeps one copy, so it
       can't drift, and its column mapping is one declarative query; but every read works out latest values from the
       log, slowing as history grows, and filters on current values can't use ordinary indexes. Trigger tables read
       as fast as any table, with typed, indexed columns; but they're a second copy, correct only while the trigger
       (procedural SQL in a migration, harder to test than Python) is, needing a rebuild command to repair drift,
       and each new attribute or column changes the trigger. A materialized view fails the requirement, stale until
       refreshed; so does writing both from the application, which a hand edit to the log bypasses. **(Claude)**
       Would it be better the other way round, the log capturing its values from the tables? **(owner,
       2026-12-11)** Likely yes; it's the usual direction for history. Current values are ordinary Django models
       (tasks with real columns; template-specific attributes, which vary per template, in one generic table), read
       and written normally. A trigger on those tables appends each change to the log, so every write path is
       recorded, the admin panel and psql included, and the trigger only appends, far simpler than mapping the log
       back onto columns. A trigger can't see the Python context, so the application passes each transaction's
       origin (item 32) in a transaction-local setting the trigger reads; a psql edit is recorded with no origin.
       django-pghistory does this
       (triggers, with `pghistory.context` attaching metadata and middleware the user); its release (3.9.2) declares
       Django up to 6.0 with no upper pin, so 6.1 installs but is untested. Costs: hand edits go to the tables, and
       editing the log by hand no longer changes current values, the log being history; the tables persist the live
       state and the log serves migrations, with replayed entries keeping their original origin and time; and a
       trigger bug corrupts history rather than what people see, caught at a migration's preview. R4.2's audit logs
       come from the same history. Proposed: tables first, the log captured by trigger. **(Claude; owner approved,
       2026-12-15)** Only raw SQL lacks an origin, the admin panel going through the application. A hand SQL edit
       to a derived attribute doesn't detach it and is ephemeral, overwritten at the next recompute: SQL edits fix
       something broken, and the fix for a derived value belongs in the attribute it's derived from. **(owner,
       2026-12-15)** SQL edits aren't accounted for at all: they're a developer tool for surgically fixing errors,
       exact and without immediate side effects, so they wake nothing and ripple nowhere, to plain attributes too.
       **(owner, 2026-12-15)**
19. Automations run the way a template does and take no parameters, besides built-in ones every automation gets. An
    automation needing a value from outside it queries an attribute; one needing a value from another context running
    in parallel has its author handle the synchronization, passing it through attributes. **(owner, 2026-12-11)**
    This withdraws Claude's explicit value passing.
20. Reminders (R3.1, R3.3 to R3.5) are task settings, like a due date: who, when (R3.7's three timings), daily nagging
    and escalation, with defaults per template. The engine schedules them; bindings never send reminders.
    **(Claude)** Reminders are task settings. A plain task's come from the built-in template (item 14). In a
    template, reminders are made of the same pieces as anything else it does, but the editor has dedicated reminder
    sections, and the builder writes those pieces for you; advanced templates and automations build them by hand and
    can customize them further. **(owner, 2026-12-11: how the owner envisions it, not a ruling, and not to be read
    narrowly)** This withdraws Claude's engine scheduling reminders that bindings never send. A reminder is likely a
    prebuilt automation: it takes configuration (which users to remind, and the like) and returns a closure, or a
    partial, following the automation protocol; a closure is preferred for its explicit typing. The built-in task
    template has it built in, configured from the options given when a plain task is created; in custom templates
    the builder wires it to the parts of the run that want reminders. **(owner, 2026-12-11)** A closure holding
    values freezes them, and a task's assignees change (R2.12: team members come and go), so the configuration also
    accepts attributes, which the closure reads when it runs, in the run's context (item 11):
    `remind(to=task.assignees)` reminds whoever is assigned at that moment. **(Claude)** The automation accepts many
    shapes for the users, an attribute of the template's data source among them, which the closure queries when it
    runs rather than when it's defined; whether it's static or dynamic, and how, is the author's choice. **(owner,
    2026-12-11)**

### Execution

21. A run claims specific values from data sources, not whole sources; an event on a claimed value wakes the run.
    **(owner, 2026-11-30)** A run wakes on all its declared attributes by default; a template can opt any out.
    **(owner, 2026-12-01)** Any wake declaration, a plain attribute or a compound, can set a cooldown: when it fires
    again within the cooldown, the extras don't wake. The default is none, since a person who changes a value and
    changes it again within the cooldown would leave the run never recalculating from the final value. **(owner,
    2026-12-09)** The extras collapse into one wake at the cooldown's end instead of being dropped. An event carries
    no value (item 2), so that one late wake reads the latest values and the final change is always handled.
    **(Claude, challenge; owner approved, 2026-12-09)** Declarations are a mapping from each attribute or compound to
    its cooldown; a list or tuple is accepted too, giving each the default, so declarations needn't be verbose. The
    scaffolding assigns the cooldowns. **(owner, 2026-12-09)** This withdraws Claude's `.cooldown(...)` method. The
    cooldown sits outside the compound, so it isn't part of its identity (item 23): the compound is still evaluated
    once for every run, and each run applies its own declaration's cooldown, on its own timer, when the result
    reaches it. **(Claude)** Declarations are the wakes; that's their whole purpose. **(owner, 2026-12-10)** So not
    waking on an attribute means reading it undeclared (item 29), which replaces the opt-out above. **(Claude)** A
    cooldown on a queue in a creation table only rate-limits it, one creation per cooldown: the queue keeps firing
    while it has items, so nothing is lost. **(owner, 2026-12-10)** This withdraws Claude's exclusion of creation
    tables. Every binding (item 7) takes a cooldown, in the same mapping or list whatever its target. **(Claude; owner
    approved, 2026-12-10)**
22. Compounds: a set of attributes plus a Python function returning whether to wake. A template's own stored
    attributes follow the data source protocol, so compounds can use them; only the scheduler's internal per-request
    attributes are excluded. **(owner, 2026-12-01 and 2026-12-02)** Templates are themselves a data source that
    always points to the template currently executing, likely found from the execution stack. Compounds exist to move
    a template's check out of its main code into something small and self-contained, cheap to run many times without
    the scaffolding around template and automation execution. **(owner, 2026-12-04)** A template's data source lives
    outside it, in the scaffolding that creates, wakes and runs templates, which passes it in through a `contextvars`
    context; the scaffolding runs a compound in its template's context too, so both see the same source. **(owner,
    2026-12-04)** This withdraws Claude's resolving such references at creation. Batching (item 23) must then key a
    compound that reads the template's own attributes per run: `template.priority` has the same name in every run, so
    matching by name alone would share one result across runs whose priorities differ. Such a compound is evaluated
    once per run that declared it, in that run's context. The context only says which run's attributes are meant; the
    compound still reads only those it declared, or it wouldn't be re-evaluated when another changes. **(Claude)**
    Matching stays by name: when a context-dependent attribute is bound into a compound, an ID from that context is
    joined to its name, so it never matches another run's. **(owner, 2026-12-07)**
23. Compounds are matched and batched: the same compound is called once and its result used by every run that
    declared it. The same compound means the same set of attribute names, compound function and extra parameters;
    declaration order is irrelevant. **(owner, 2026-12-01)** Attributes are always declared prefixed with their
    source: `datasource.attribute`. **(owner, confirmed 2026-12-01)**
24. A compound function gets its attributes by name, sees only them and depends only on them, so it's evaluated
    without loading a run and never calls out. **(Claude; owner approved, 2026-12-07)**
25. Relative times are a prebuilt compound over one datetime attribute, with an offset passed at declaration, or taken
    from a second, timedelta attribute when the offset must change too. **(owner, 2026-12-02)** This withdraws
    Claude's binding parameters that follow an attribute. Like cron (item 26), its function can't ask for a wake, so
    it hands the date attribute and offset to the scheduler, which keeps the wake and moves it when either changes.
    **(Claude; owner agreed, 2026-12-02)**
26. The scheduler implements the data source protocol. **(owner, 2026-11-30)** Scheduled wakes are compounds, with no
    separate request interface. **(owner, 2026-12-01)** A compound function can't ask for a wake, so cron lives in the
    scheduler, which keeps a registry of cron strings and their subscribers. The cron compound takes only a cron
    string and is a no-op: whatever parses compound declarations recognizes it, passes the string to the scheduler's
    cron intake, and binds to the wake attribute the scheduler gives back. **(owner, 2026-12-02)** This withdraws
    Claude's call that the wrapper asks for one wake at a time, and the missing year and weekday ticks with it, since
    the scheduler computes cron itself. The scheduler offers both as attributes built from arguments
    (`scheduler.cron("0 9 * * 1-5")`, `scheduler.at(run.install_date, -timedelta(days=3))`): the same registry and
    intake, declared like any attribute, with no no-op compound and no special case in the parser. **(Claude; owner
    approved, 2026-12-02)** A schedule is registered at declaration: the declaration asks the scheduler for a handle
    that wakes at the requested time, unique to that time, so templates asking for the same time share it. **(owner,
    2026-12-07)** This rescinds the owner's unique wake ID per template (2026-12-02), which kept a group mixing a
    schedule with a condition from batching across templates, and withdraws Claude's per-run and publish-time IDs.
    The handle can be the normalized time itself (cron string or timestamp), so every process gets the same one at
    import without asking the scheduler. A relative time's moment depends on each run's date, so the scheduler
    computes it per run (item 25); runs landing on the same moment share its handle. **(Claude)** A handle wakes only
    its subscribers, and a creation table subscribes once its template is published, so a draft creates nothing.
    **(Claude; owner approved, 2026-12-09)**
27. Boolean compounds (and, or, not) ship prebuilt, or compounds support Python's operators. **(owner, 2026-12-02)**
    Proposed: `&`, `|` and `~`, as Django's `Q` objects use, building the prebuilt and/or/not underneath, whose
    identity ignores operand order. `and`, `or` and `not` can't be overloaded, so a compound used with them raises an
    error rather than silently picking one side. Comparisons stay prebuilt compounds (`equals(store.status, "open")`),
    since `&` binds tighter than `==`. **(Claude)** At evaluation the cron part is a no-op returning true: the firing
    has already happened, and that true combines with the rest. **(owner, 2026-12-02)** Challenge: a compound is
    evaluated when any of its attributes changes, so in `cron("0 9 * * *") & equals(store.status, "open")` the store
    opening at 14:00 evaluates it, the cron part returns true though nothing fired, and the run wakes at 14:00.
    **(Claude, challenge)** Fix: the cron part returns true only when the cron's firing caused the evaluation; an
    extra evaluation is harmless, since the whole then returns false. **(owner, 2026-12-04)** This withdraws Claude's
    rule that only moments wake an `&`. The same holds for relative times (`scheduler.at`) and for a button used in a
    compound, whose values also outlast their moment. **(Claude; owner approved, 2026-12-04)** To a template, a
    relative time wakes exactly like a fixed "wake me at" time. **(owner, 2026-12-04)** For batching, each branch of
    an `|` is its own compound, so a branch shared across compounds (the same 12:05 time) is computed once and fires
    every compound holding it. **(owner, 2026-12-07)** Generalized: every compound is rewritten as an `|` of `&`
    groups (`(a | b) & c` is `(a & c) | (b & c)`), each group its own compound, so an `|` at the top is just several
    wake declarations; one change that makes several groups true wakes the run once. **(Claude; owner approved,
    2026-12-09)** Build note, no tradeoff: a branch that's only a schedule needs no evaluation, since the scheduler
    fires it directly. **(Claude; owner agreed, 2026-12-11)** The owner asked why comparisons can't overload `==`
    (`__eq__`), which then needs `__hash__` for compounds to be mapping keys (item 21) (2026-12-11). They can, as
    SQLAlchemy's columns do, so this
    replaces Claude's prebuilt comparisons: `(store.status == "open") & (store.region == "east")`. Each comparison
    needs its parentheses, since `&` binds tighter than `==`; without them Python reads a chained comparison, which
    calls `bool()` on the middle result. So a compound's `bool()` raises, and a missing parenthesis, or `and`, fails
    at declaration rather than silently picking one side. A dict compares keys with `==` when their hashes match, and
    our `==` returns a compound, so the one exception is the result of `==` and `!=`, whose `bool()` answers whether
    both sides are the same declaration (item 23's identity), as SQLAlchemy's does; `__hash__` hashes that identity.
    On a run an attribute is its value (item 13), so `==` in a body is ordinary. **(Claude; owner approved,
    2026-12-11)**
28. In the builder, schedules are only `scheduler.cron(...)` and `scheduler.at(...)`; declaring a raw tick (minute,
    day) is for advanced templates. **(Claude; reworded for item 26 and owner approved, 2026-12-11)**
29. A template can read an attribute without declaring it, and never wakes on it. **(owner, 2026-12-01)** Every read
    is fresh from the source, declared or not; caching is the source's business (decision 21). This withdraws
    Claude's stored copy of declared values, which gave declarations a second purpose besides waking (item 21).
    **(Claude, 2026-12-11; consequence of declarations being the wakes)** A source should cache a value that needed
    computing for as long as it hasn't changed, and hot values in a cache shared across processes. **(owner,
    2026-12-16)** How (Django's cache framework over the database, or a cache server) is a build-time choice.
    **(Claude)**
30. Moving a due date, through its attribute or by hand, is an attribute change, so an event anything can bind to;
    reminders follow their date by themselves. **(owner raised, 2026-12-01; Claude; owner approved, 2026-12-11)**
31. Every source lists the attributes it offers; returns a value when read, computing it then if it wants; accepts a
    run's claim and reports each change, however it learns of it (webhook, polling, timer); drops the claim when the
    run finishes. **(Claude; owner approved, 2026-12-11)** Still to review: whether sources can be guaranteed thread
    safe and shared across processes; most will likely go through the database, which solves most of that. **(owner,
    2026-12-11)** One case for that review: a schedule is registered at declaration in every process that loads its
    template (item 26), but must fire once, so the clock runs in one process (the worker, decision 15) and the others
    only subscribe. **(Claude)** The schedule might live in the database instead. **(owner, 2026-12-11)** Then it's
    shared across processes and survives restarts. A handle needs nothing stored, being the normalized time (item
    26), so the database holds the subscriptions (which runs and published templates wait on which handle) and the
    pending moments, delayed cooldown wakes included. Firing still happens once: the worker's clock (decision 15)
    reads those rows. Writing at subscription rather than at import also keeps database access out of code loading,
    which Django warns against. **(Claude; owner approved, 2026-12-11)**
32. One wake at a time per run, in order. **(Claude)** No, or at least a static flag saying whether a template
    tolerates parallel wakes, on by default so simultaneous edits in the web editor don't feel weird. A template's
    private data source keeps its attributes thread safe, and possibly synced across processes, depending on how
    execution is spread over processes (each run might live in one process, so its wakes always happen in the one
    that created it); to be discussed in detail. **(owner, 2026-12-11)** Challenge: thread-safe attributes stop two
    wakes corrupting one value, but not a stale result. The install date is set to the 5th and wake A starts; it's
    corrected to the 6th and wake B starts, finishes first and sets due dates from the 6th; A then finishes and
    overwrites them from the 5th, and nothing wakes to fix it. Proposed: one wake at a time per run, with wakes that
    arrive meanwhile collapsing into one follow-up wake, as cooldowns do; an event carries no value (item 2), so the
    last wake reads the final values. A save is the attribute change and happens at once; only the recalculation
    waits, behind at most one wake. Different runs still wake in parallel. The flag can stay for advanced templates
    whose wakes don't conflict, off by default. **(Claude, challenge; owner agreed, 2026-12-11)** How runs are spread
    over processes is still to be discussed. Wake recursion is tracked, so a wake that
    recalculates attributes that are themselves declared wakes can't loop forever. **(owner, 2026-12-09)** Most such
    chains end on their own: setting a value to what it already is isn't a change (item 1), so a body that only sets
    things wakes once more and changes nothing (item 6). **(Claude)** The tracking is a wake trace, like a
    call stack but for wakes, kept in a `contextvars` context. It works everywhere without wrapping attributes to
    learn where a change came from, and gives precise control over both wake depth and rapid wakes. **(owner,
    2026-12-09)** This withdraws Claude's option of a run's own changes never waking its body. A change made outside
    any wake (a person, a source, a scheduled moment) starts an empty trace; a change made during a wake passes on the
    current trace to whatever it wakes, in this run or another. **(Claude)** A wake past the depth limit isn't
    delivered: the change itself still saves, and an administrator is alerted with the trace. **(Claude; owner
    approved, 2026-12-11)** Claude's notes:
    1. A context doesn't cross processes, and a wake usually runs in another one, so each pending wake stores its
       trace and the scaffolding restores it into the context when the wake runs.
    2. A change must be reported (item 31) in the process that made it, where the trace is; a source that learns of
       its changes later, from the database (a trigger, a poll of our own tables), loses it.
    3. A delayed wake (item 21) carries the deepest trace among the fires it collapsed, or every cooldown would
       restart a loop at depth 0.
    4. A loop through an outside system (an automation changes NinjaOne, a later poll reports it, the run wakes and
       changes it again) starts a fresh trace each time; only a rapid-wake limit counted per run, whatever the trace,
       can see it. So both limits are kept: depth from the trace, rapid wakes per run. **(owner approved,
       2026-12-10)**
    5. With the challenge above, a wake arriving while one runs joins the follow-up wake, which, like a delayed wake,
       carries the deepest trace it collapsed.

    Self-waking is blocked. A data source attribute, when written, checks whether the writing context woke from that
    same attribute changing, and the scaffolding uses that to suppress the extra wake; unless there's a better
    shape. Any problem self-waking could solve almost certainly has a better solution, or means the system needs
    extending, so it's blocked entirely rather than allowed. **(owner, 2026-12-11)** Shape proposed: checking only
    the attribute it woke from misses a body that woke on `status` and writes `completed_at`, which it also wakes on.
    The trace already names the run making a change, so the dispatch skips that run: a change made during a run's
    wake never wakes that same run, body or bindings, whichever attribute it is, and nothing is checked on write.
    The rejected 2.2.1 failed on detecting where a change came from, which the trace now does. Only the run making
    the change is skipped, not runs earlier in the trace: a parent woken when its subtemplate finishes, after the
    parent changed something the subtemplate uses, is legitimate. The cost: a binding on one of a run's own
    attributes fires only when something outside the run changes it; when the run changes it, it does what's needed
    there. A constructor's writes don't wake its run either, the body's first run following anyway (item 6). With
    this, a body never wakes itself again (above), and the limits only meet loops through other runs or outside
    systems. **(Claude)** A better shape, but where a change comes from must be identified, or a hand change made
    during a wake could have its own wake suppressed; at minimum each change's origin is tracked, likely simplified
    to "was this a hand change?". **(owner, 2026-12-11)** The origin is the change's trace plus, for a change made
    through the interface, the person who made it. A hand change is made in a person's request, whose context has no
    trace, so it's never taken for the run's own change even mid-wake; it joins the follow-up wake. "Was this a hand
    change?" alone can't decide suppression: a parent's or a source's change landing while a run is mid-wake isn't a
    hand change either, and must still wake it. So suppression asks "did this run make it?", from the trace, and
    detaching (item 6) asks "was it a hand change?", from the person. **(Claude; owner approved, 2026-12-11)**

    How runs are spread over processes, proposed, building on decision 15 (one worker; each automation run its own
    short-lived child process with a time limit, two at once to start):
    1. No run lives in a process. Every wake and every creation is dispatched by the worker into its own child
       process, which loads the run from the database, works in one transaction and exits. A run living in one
       process (owner, above) would mean an idle process per open run, or pinning runs to processes, for nothing the
       database doesn't already give.
    2. One wake at a time per run is the dispatcher's job: it doesn't start a run's wake while one is in flight,
       arrivals joining the follow-up wake, with a lock on the run's row as a backstop.
    3. Template code (constructors, bodies, automations) runs only in the worker, never in the web process, which
       saves changes and queues their wakes. A creation started by hand waits for the worker's result and goes ahead
       of queued background work, so the person isn't stuck behind it. The web server then never runs imported code.
    4. This answers item 31's thread-safety review: a wake has a process to itself, so nothing is shared between
       threads, and sources keep nothing in memory that another process needs; whatever is shared lives in the
       database.

    **(Claude; owner approved, 2026-12-16)**
33. `datasources/` holds the protocol, the registry and standalone sources (the Zoho inbox; later NinjaOne, carriers,
    shipments). Any app can implement the protocol in its own `datasources.py`, found at start-up the way Django finds
    `admin.py`: the scheduler in `automations/`, people and teams in `accounts/`, task states in `tasks/`. The owner
    raised that built-in systems like the scheduler implement the protocol without living in `datasources/`. Amends
    decisions 18 and 21. **(Claude; owner approved, 2026-12-11)**
34. Prebuilt compounds are Python, with their evaluation time logged; one moves to Rust only if that log shows it
    matters. The owner asked whether they should be Rust: the boundary costs well under a microsecond a call, but the
    work is microseconds too, and a compiled extension adds a Rust toolchain and per-platform wheels to every build.
    **(Claude)** Their evaluation time is measured during development, and the move to Rust decided then and there.
    **(owner, 2026-12-11)** This replaces the production log.
35. Sources can appear or disappear after a template is defined, and templates need catchalls over every record of a
    kind (all stores). **(owner, 2026-12-02: needs planning)** Proposal: a kind of record is itself a source, offering
    queue attributes for records added, removed and changed, each item naming the record; a catchall declares one
    ("a store was added" in a creation table starts its onboarding). A record removed while runs claim it is marked
    gone rather than deleted, so those runs get an event instead of a broken reference. **(Claude)** Refined, queues
    having since become creation-only (item 10.4) and statically filtered (item 10.3):
    1. One run per record, started as the record appears: the kind's "added" queue in a creation table (a store
       opening, R2.7), "removed" likewise. The item names the record, which the new run keeps as its own attribute
       and reads the record through.
    2. One run over every record existing when it fires: the kind offers its current records as a list attribute,
       read fresh, so a scheduled run (the weekly store lists, R3.2) reads it at creation and binds a subtemplate per
       record. A run that wants records added while it's open declares the list and wakes on it.
    3. No "changed" queue: an open run already wakes on the attributes it claims of its record (item 21), and a
       creation off one specific change (a store's manager replaced) is a filtered queue the source declares (item
       10.3) when one is needed.
    4. Deleting a record marks it gone, as deleting a task archives it (R11.4), whether or not runs claim it: nothing
       to check, and history never points at nothing. "Gone" is an ordinary attribute a claiming run can bind to
       (item 30); gone records leave the list and the pickers.
    **(Claude)** On hold: first, what catchalls would be used for. **(owner, 2026-12-15)** Claude's candidates: every
    record on a schedule (weekly store lists, R3.2); each record's own dates (a store's permit renewals, a shipment's
    expected arrival, R2.15); each record's state, from later sources (a device offline); a record appearing or
    disappearing, likely the rarest, since a store opening, a hire and a termination start before the record exists
    or is removed. The first three are "for every store, for as long as it exists", stores existing at publish
    included, which the "added" queue above misses. **(Claude)** The dates and states cases are generics, not
    catchalls: the template uses a specific record's attributes, the record unknown when it's written and filled in
    at creation, as when someone opens a task from a template that asks for a store number. **(owner, 2026-12-15)**
    Decision 21's input fields already are that: a store input field, filled by a person, prefilled, or taken from
    the firing event. A record appearing is one too, the queue item naming the record. What's left is the schedule
    case: a creation that fills a record input field with every record of the kind, one run each. **(Claude)**
    Catchalls are left out: no use for them is foreseen soon, and they'd be complexity the first release doesn't
    need. **(owner, 2026-12-15)** This withdraws the refined proposal's points 1 to 3. Point 4 still applies to
    generics: a store input field can point at a store deleted while the run is open. **(Claude)** Templates don't
    clean up after a removed record themselves: the scaffolding does, or templates get default behaviour they can
    override. A ticket or task whose record is deleted is archived: it stops waking and is closed automatically.
    Viewing it while archived recalculates its derived attributes first, so it doesn't look frozen in time, unless
    they need data no longer available. **(owner, 2026-12-15)** Claude's notes:
    1. "Relies on" means the records filled into the run's input fields (the store an opening is for), not people
       assigned its tasks; otherwise someone leaving closes all their open work, which needs reassigning instead.
    2. A run removing its own record (a termination marking the person gone, then collecting equipment) isn't
       archived by its own change, as with self-waking (item 32).
    3. Our own records (stores, people, teams) are kept and marked gone (point 4 above), since kept tickets name
       them; "data no longer available" is an outside source's record (a deleted email, a retired device).
    4. Calls: recalculated values are for display, not saved, so an archived run's history stays as it closed; a
       value whose data is gone shows its last saved value, marked as such.

    **(Claude)** 1 approved. **(owner, 2026-12-15)** Records are never removed in practice: an employee is marked
    inactive, a store closed, and a record is deleted only when legally required, so this handling concerns true
    deletion alone. A template reacting to inactive or closed does so itself, custom to it. A run never removes its
    record in a way that should archive it. **(owner, 2026-12-15)** This withdraws note 2, and point 4 of the refined
    proposal and note 3 with it: there's no system-wide "gone"; inactive and closed are each kind's own attributes,
    and "data no longer available" covers a legally deleted record of ours as well as an outside one. **(Claude)**

### Examples (R4.5 item 7)

36. A termination's approval is completing a task assigned to the approver: the button is that task's completion, or
    an event fired when the relevant part of it is completed. **(owner, 2026-12-02, agreeing with Claude's task)** A
    refusal cancels the ticket. **(Claude)**
37. Outgoing automations (password resets) are advanced Python, one per outside system, written by Claude (R4.3);
    credentials live in administrator-only settings, never in files. **(Claude; owner approved, 2026-12-11)**
38. First-release data sources: the Zoho inbox, people, teams, stores, each template's own two, and potentially
    shipments. Later, in no set order: Jotform (where termination workflows start), NinjaOne, and shipments if not
    first. Whether a shared Zoho inbox can be read at all needs research. **(owner, 2026-12-11)** This replaces
    Claude's list. Research (2026-12-16): Zoho's documentation shows shared-mailbox emails readable through its
    client SDK (`isSharedInbox`, with an `accId` for attachments), and its REST API lists a user's accounts
    (`GET /api/accounts`) and each account's messages, but it doesn't say whether a shared mailbox is among those
    accounts, what role the token needs, or whether IMAP reaches one; its shared-mailbox help pages are gone.
    Options: (1) try it against the company's Zoho once an API client exists, a short test; (2) if that fails, a
    rule forwards the shared address to a mailbox the system owns, read through the documented API or IMAP.
    Proposed: (1), with (2) as the fallback. **(Claude; owner approved, 2026-12-16)**

### Open questions

39. Is the termination form outside this system today, and who fills it in? Partly answered: it's a Jotform form,
    where termination workflows start (item 38). **(owner, 2026-12-11)** Who fills it in is still open.
40. Which accounts does approving a termination reset (the manager's own, the store's shared logins), in which
    systems?
41. Can a termination be refused?

    39 to 41 are deferred, with item 36's refusal: the termination likely won't be automated in this system until
    much later. **(owner, 2026-12-16)**
42. In the store opening, which pieces' completion should start something, and what? Deferred: any piece can start
    something when completed, so which do is the store opening template's content, settled when it's built. **(Claude;
    owner approved, 2026-12-16)**
43. Not yet discussed: the editor's Python file format and its `ast`-checkable structure; which imports advanced
    automations get. Proposed:
    1. The format is build-time detail following items 4 to 8: static parts as class attributes, constructor and
       body as methods, bound automations as decorated methods. The editor writes one fixed shape and the `ast`
       check accepts exactly that shape, so the two are written together.
    2. The editor regenerates the file from what it shows on every save, so comments and formatting added by hand
       don't survive an editor save; a file edited into a shape the editor can't show stays advanced (R4.5 item 5).
    3. Imports in files imported through the interface are an allowlist, checked with `ast` on import, to keep code
       going through the engine rather than for security (R4.5 item 4): the automation API (templates, sources, the
       scheduler, compounds) and pure standard-library modules (`datetime`, `zoneinfo`, `re`, `json`, `math`,
       `decimal`, `itertools`, `functools`, `collections`, `dataclasses`, `enum`, `typing`). Left out: Django's ORM
       and the database, whose writes would skip origins and wakes; files, processes, sockets and `importlib`; and
       HTTP clients, since outside systems are reached through integrations added by release (item 37, decision
       21). Code in the repository isn't limited. Adding a module is a code change.

    **(Claude)** 1 amended: bound automations can also be registered in an attribute on the class, mostly for an
    automation defined outside it; the rest, 2 and 3 included, is fine. The generated file is meant to be read,
    often as the foundation of a later advanced automation, so it's written to be human readable, type hints and
    all. **(owner, 2026-12-16)**
    Binding an automation works almost the same way as binding wakes: the core is a registry on the class itself,
    and a decorator only adds the decorated method to that registry, as syntactic sugar (item 7). **(owner,
    2026-12-16)** Calls: the editor writes the decorator for a method it generates in the class, since it reads
    better, and the registry entry for an automation defined outside (a reminder, item 20); the generated file goes
    through the project's formatter, so it reads like hand-written code. **(Claude)**
44. Tickets and tasks are never deleted, kept for the company's records since much is recorded in them; the system
    keeps them and keeps their space small once they go into long-term storage after closing (R11.4). **(owner,
    2026-12-15)** An administrator can still delete one for good, for emergencies, after confirming once or twice.
    **(owner, 2026-12-15)** Rough guess at the high end (about 100 tickets and tasks a day): their text and history
    under 1 GB a year, photos and attachments likely a few GB, and photos are already shrunk and re-encoded
    (decision 17), compressing no further. Postgres compresses values over about 2 kB on its own (TOAST, lz4 by
    default), but a run's history is many small rows it never compresses. Options: (1) closed tickets stay as they
    are, growth is measured after release (R12), and a long-term form is chosen from the numbers; (2) on closing,
    or a while after since tickets can reopen, a run's history rows pack into one compressed value, unpacked when
    viewed: several times smaller, but history across closed tickets ("what did this person change last month")
    is no longer a plain query; (3) closed tickets' photos and attachments move to cheaper outside storage, a
    settings change plus a copy (decision 17), giving up the single backup. Proposed: (1), keeping history per
    run so (2) can be added without redesign. **(Claude; owner approved, 2026-12-16)**
