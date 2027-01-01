# Martians

**One platform for a company that keeps starting new businesses, so each launch is a new page and not a new website.**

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

Martians plans to run several businesses, some paid and some free for the community. The obvious path was a website for each one, and every new website means paying again for a design, development, a domain and a server.

It also gets harder to run with every launch:

- **For the company:** money meant for the business goes into websites, and each one is managed in a different place.
- **For customers:** they have to remember which site had which service, or ask someone for the link.
- **For daily work:** hiding an offer or changing a sentence waits for a developer.

## The idea

In our meetings I suggested turning it around: **one parent company, one platform, and every business inside it as a "solution".** The name follows the idea. The domain is `martians.group`, because it is a group and not a single product.

```mermaid
flowchart TD
    M[martians.group<br>one domain, one server, one admin] --> L[Launchpad<br>training program, live]
    M --> C[Community<br>free activities, live]
    M --> N[Next solution<br>added from the admin]
```

| A website for every business | One platform |
|---|---|
| Pay for a design, a domain and a server each time | One domain and one hosting plan for all of them |
| Start every launch from zero | Add a solution in the admin, and it gets its own page |
| Customers search for the right link | Everything is under **Solutions** in the menu |
| A separate admin for each site | One admin for everything |

Launchpad, the training program, is the first solution running on it.

## Control without a developer

The team decides what visitors see, and when.

- **Pause without deleting.** One switch closes a solution, a service or a partner: its page, its menu links, and its application form if it has one. The content stays saved for the day it returns.
- **Control the details too.** A solution can stay visible while one of its programs or sections is hidden.
- **Choose what stands out.** Services and partners can be featured on the home page, and one partner in the menu.
- **Saving is publishing.** Every visible word can be edited, and the change shows at once.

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

One panel for solutions, pages, services, partners, media, the community and applicants. Any page section can go back to its original text.

![Applications](screenshots/admin-applications.webp)

[See every admin screen →](admin.md)

## Found on Google

Each solution is added to the site map by itself, and pages carry the information search engines read. On 1 January 2027, a Google search for "Martians Group" showed the site as the first result, and Google's AI summary described the company from its pages.

## Three things that had to be right

1. **Growing must not need a rebuild.** A new solution is new content in the same system. An automated test also fails if anyone writes a visible word into the code.
2. **Editable does not mean slow.** A page that is already prepared opens with no database queries.
3. **A bad release never reaches visitors half done.** Tests run before every release, and a failed step leaves a maintenance page instead of a broken site.

[See the reasoning and what each decision costs →](engineering.md)

## Tested, fast and live

Google PageSpeed scores for the live site, out of 100:

| Speed | Accessibility | Best practices | SEO |
|:---:|:---:|:---:|:---:|
| **99** | **100** | **100** | **100** |

<sub>Home page on a simulated mid-range phone with slow 4G, 1 January 2027. Scores move a little between runs. [Run it yourself](https://pagespeed.web.dev/analysis?form_factor=mobile&url=https%3A%2F%2Fmartians.group%2F).</sub>

- **Tested:** more than 400 automated tests run before every release.
- **Fast:** a prepared page needs no database queries, and fonts, images and scripts are kept small.
- **Deployed:** merging an approved change puts it on the live server by itself, after the tests pass.

## Planned next: Events

*Not built yet. This is the next module we are planning.*

**The problem:** Martians holds online meetings and workshops, some with guest speakers. Dates are announced in group chats, where a message is soon buried and people keep asking when the next one is.

**The plan:** one public page with everything that is coming up, so the team shares a single link.

- **Visitors** see the next meetings and workshops in date order, with the speaker, the topic and the link to join. No sign-up is needed.
- **Times** are shown for both Egypt and Saudi Arabia, because people join from both.
- **The team** adds, edits, postpones or hides an event from the same admin, without a developer.
- **Past events** move to their own list by themselves.

It fits the platform as it is: a new type of content, with the same admin, switches and cache as the rest of the site.

---

**Planning more than one business, brand or service?** [Tell me what you have now and what comes next](mailto:mohamed.abdullah.swe@gmail.com), and I will reply with how I would design it.

[← All projects](../../README.md)
