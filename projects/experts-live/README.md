# Experts Live Saudi 2026

**One conference, two languages, and visitors who came for different reasons.**

![Demo Day](screenshots/demo-day.webp)

| | |
|---|---|
| **Event** | Experts Live Saudi 2026, a technology conference in Riyadh |
| **My role** | Design and development of two sites |
| **Users** | Speakers, startup founders, investors and the organisers |
| **Stack** | Next.js 16, TypeScript, PostgreSQL 16 |
| **Live** | [Call for speakers](https://global.expertslive.sa/speakerreg) · [Demo Day](https://experts-live-landing-page.vercel.app) |

<sub>The people and companies in the form screenshots are invented.</sub>

## The problem

The conference needed a call for speakers, and a page for its Demo Day, where startups pitch to investors.

- **Two languages with equal weight.** Arabic reads right to left and English left to right. Translating an English page is not enough: direction, fonts and line lengths all change.
- **Different visitors on one page.** A founder brings a pitch deck. An investor wants a seat. Showing both the same long form loses both.
- **Organisers who work in Excel.** They need the applications as a file they can open and sort, with Arabic names intact.

## Design decisions

| Decision | The simpler option, and where it breaks | What this design costs |
|---|---|---|
| **Each language has its own address**, with the direction set by the server | Switching the text in the browser. The page flashes in the wrong direction, and search engines see one language | Every text is written twice, in matching files |
| **One form that changes with the visitor** | Two separate forms, with the same contact fields and checks maintained twice | The form has to know which fields belong to whom |
| **One applications table**: shared columns for contact details, and a flexible part for the rest | A table for each type of visitor, and then a third one for the next type | The database checks the shared columns, and the code checks the flexible part |
| **One set of rules for the browser and the server** | Writing the checks twice. Sooner or later they disagree | Both sides must use the same language, here TypeScript |
| **Store a scrambled form of the visitor's address** | Keeping the real IP address, which is personal data nobody needs | It can show repeats, and cannot show who |

## How an application works

```mermaid
flowchart LR
    A[Visitor opens<br>Arabic or English] --> B[Fills the form]
    B --> C{Checked in the browser,<br>then again on the server}
    C -- needs a fix --> B
    C -- looks like a bot --> D[Nothing stored]
    C -- valid --> E[(PostgreSQL)]
    E --> F[CSV for the organisers]
```

## Demo Day

One form serves two audiences: founders apply to pitch with a deck link, and investors ask for an invite. Each sees only their own fields.

| The form | Pick your path |
|---|---|
| ![Form](screenshots/demo-day-form.webp) | ![Paths](screenshots/visitor-paths.webp) |

## Call for speakers

Six fields, a live character counter, and clear messages in the visitor's language.

| The page | The form |
|---|---|
| ![Call for speakers](screenshots/call-for-speakers.webp) | ![Speaker form](screenshots/speaker-form.webp) |

<img src="screenshots/arabic-phone.webp" alt="Arabic page on a phone" width="260">

## How it is built

- One set of validation rules shared by the browser and the server
- Pages are prepared in advance, so they open fast
- Styles are written from design tokens, with no UI library
- Fonts are hosted with the site, for Arabic and Latin
- Forms work with the keyboard and with screen readers
- A hidden trap field, a size limit and a limit on repeated requests
- Visitor addresses are stored only as a salted hash

---

[← All projects](../../README.md) · Need something similar? [Email me](mailto:mohamed.abdullah.swe@gmail.com)
