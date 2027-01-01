# Martians: how the system is designed

**The reasoning, and what each decision costs.** The [short version](README.md) covers what the site does.

## Thinking it through

**Where does a new business live?** This question came first. A separate site for each one repeats the design, the domain, the server and the admin. So a business became a record called a solution, with its own page, lists and visibility, inside one parent site. Three more questions follow from that.

**1. How often does content change, compared with how often it is read?** Reading happens far more than editing. So the work belongs at the moment of saving, and a visit should only read what is ready.

**2. What does "editable" really mean?** If one label stays in the code, the promise is broken and the team calls a developer again. So the rule became absolute: no visible text in the code, and a test that fails if someone adds one.

**3. What happens if the team breaks something?** Every section has a default. What the team saves sits on top of it, so removing the change brings the original back.

## Engineering decisions

| Decision | The simpler option, and where it breaks | What this design costs |
|---|---|---|
| **Every business is a solution inside one site** | A website for each one. Cost and maintenance grow with every launch | Solutions share one server and one release, so a mistake in one could reach the others. Tests run before every release |
| **A standard page for new solutions, and a custom page when one needs it** | A custom page every time brings the developer back into every launch | A special layout, like Launchpad's, is still development work |
| **Keep content ready, and clear only what was edited** | Refreshing everything every few minutes. Edits appear late, and the work repeats for nothing | Each type of content must know which pages depend on it |
| **Public pages without sessions or cookies** | The framework's default starts a session for every visitor, and that is work on every page | The form needs other protection: request limits, a trap field and a minimum filling time |
| **Save the application first, send the email after the reply** | Sending inside the request. A slow mail server makes the applicant wait, or see an error | The admin list is the source of truth, and the email is only a notice |
| **Tell bots "received" and store nothing** | Showing an error teaches them what to change | A person who sends the form within four seconds would be treated as a bot |
| **Defaults in code, changes in the database** | Copying all texts into the database once. Then there is nothing to go back to | Two layers to merge, done in one place |
| **A ready admin framework, adapted to the supplied look** | Building every admin screen by hand takes time that visitors never see | The design works within what Filament allows |

### From an edit to the visitor

```mermaid
flowchart LR
    V[Visitor] --> P[Public pages<br>no session, no cookies]
    P --> C[(Content cache)]
    C -. first read only .-> DB[(MariaDB)]
    T[Team] --> A[Filament admin]
    A --> DB
    A -- save clears only<br>the changed content --> C
```

The team presses save, the matching part of the cache is dropped, and the next visitor sees the new text. Tests check that a cached page runs **zero database queries**, and that a page with many rows runs no more queries than a page with one.

## What is inside

| Page | Purpose |
|---|---|
| `/` | Hero, about, services, solutions, partners, latest media and contact |
| `/services` | One chapter per service with a sticky index, and a page for each service |
| `/solutions/launchpad` | The training program: tracks, internships, comparison, FAQ and the application form |
| `/partners` | Partner companies with filters by field, and a page for each one |
| `/community` | The Martians community: tracks, activities and group links with QR codes |
| `/media` | Photos, videos and news |

Light and dark themes, menus that work with the keyboard, and animation that stops for people who ask for less motion.

## Security

- A strict Content Security Policy on public pages, with no inline scripts except one allowed by hash
- Form protection: five applications per ten minutes for each address, a hidden trap field, a minimum filling time and a size limit
- Picture links are checked without letting the server reach internal addresses
- Admin HTML is cleaned on save and again before it is shown, and SVG uploads are refused
- CSV cells cannot run as spreadsheet formulas
- `composer audit` runs in CI and stops the build on a known vulnerability

## Quality and deployment

```mermaid
flowchart LR
    A[Pull request] --> B[CI: audit, code style,<br>400+ tests, build]
    B -- green --> C[Merge to main]
    C --> D[Automatic deploy]
    D --> E[Maintenance on, upload,<br>install, migrate, cache]
    E --> F[Live]
```

If a deploy step fails, the site stays in maintenance mode instead of showing a broken page.

## What the project taught me

- **"Everything is editable" is a promise to test.** The first versions still had labels in the code. Moving them all out took a full pass over the site, and the automated check is what keeps it true.
- **Small visual faults come from technical choices.** The moving background ran twice as fast on 120 Hz screens, because it counted frames. It now counts time.
- **Libraries age while a project is running.** A security update for the admin framework arrived within weeks of launch, so the build now stops when a package has a known vulnerability.

**What I would add next:** a message to applicants when their status changes, and a simple view of which step of the form people leave.

---

[← Back to Martians](README.md) · [All projects](../../README.md)
