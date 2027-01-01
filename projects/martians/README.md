# Martians

**A company platform where the team controls every word, and a cached page opens without touching the database.**

![Home](screenshots/home.webp)

| | |
|---|---|
| **Client** | Martians, a technology group |
| **My role** | System design, back end, turning the supplied screens into a working interface, deployment |
| **UI design** | Screens supplied by the client |
| **Users** | Visitors, applicants to the training program, and the company team |
| **Stack** | Laravel 12, PHP 8.5, MariaDB, Filament 5, Tailwind CSS 4 |
| **Live** | [martians.group](https://martians.group) |

<sub>The source code belongs to the client and is private. Applicants and partners in the screenshots are invented.</sub>

**This page is the short version, about two minutes.** Want more? [How the system is designed](engineering.md) is for engineers, and the [team guide](admin.md) shows every admin screen.

## The problem

Martians runs services, partnerships, a community and a training program under one name. The site had three jobs that pull against each other:

- The team changes its words often, and should not wait for a developer.
- Visitors should get a fast page.
- Nobody who applies to the training program should be lost.

## The solution

A site where every visible word comes from an admin panel. Saving is publishing: the change shows at once, and only that part of the site is prepared again. Everyone else keeps getting a page that is already ready.

| Services | Launchpad |
|---|---|
| ![Services](screenshots/services.webp) | ![Launchpad](screenshots/launchpad.webp) |

| Application form | Community |
|---|---|
| ![Form](screenshots/application-form.webp) | ![Community](screenshots/community.webp) |

## From applicant to student

```mermaid
flowchart LR
    A[Visitor opens Launchpad] --> B[Three steps:<br>about you, education, goals]
    B --> C{Server checks<br>every field}
    C -- needs a fix --> B
    C -- looks like spam --> D[Nothing stored]
    C -- valid --> E[(Saved as New)]
    E --> F[Email to the team]
    E --> G[Admin: Applications]
    G --> H[Contacted]
    H --> I[Accepted]
    H --> J[Declined]
```

An application is saved first, and the email comes after. If the mail service fails, the application is still in the list.

## What the team gets

One panel for pages, services, partners, media, the community and applicants. Every section can be hidden, or returned to its original text.

![Applications](screenshots/admin-applications.webp)

[See every admin screen →](admin.md)

## Three things that had to be right

1. **Everything is really editable.** An automated test fails if anyone writes a visible word into the code.
2. **Editable does not mean slow.** A page that is already prepared opens with no database queries.
3. **A bad release never reaches visitors half done.** Tests run before every release, and a failed step leaves a maintenance page instead of a broken site.

[See the reasoning and what each decision costs →](engineering.md)

---

**Does your team wait for a developer to change a sentence?** [Tell me what you update most](mailto:mohamed.abdullah.swe@gmail.com), and I will reply with how I would design it.

[← All projects](../../README.md)
