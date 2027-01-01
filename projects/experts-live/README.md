# Experts Live Saudi 2026

**Two bilingual event sites for a technology conference in Riyadh: a call for speakers, and a Demo Day page for startups and investors.**

**Live:** [Call for speakers](https://global.expertslive.sa/speakerreg) · [Demo Day](https://experts-live-landing-page.vercel.app) · **Stack:** Next.js 16, TypeScript, PostgreSQL 16

![Demo Day](screenshots/demo-day.webp)

<sub>The people and companies in the form screenshots are invented.</sub>

## What was needed

| Need | What was built |
|---|---|
| Arabic and English treated equally | Separate right-to-left and left-to-right pages, with the title in both languages side by side |
| Applications collected in one place | Forms saved in PostgreSQL, and exported to a file that opens correctly in Excel in Arabic |
| Different visitors want different things | A section where visitors pick who they are and see what to do next |
| The page must not stay open after the event | Tickets and forms are built to close on their own when the event starts |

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

## After the event

The latest version of both sites closes by date: buttons change, forms become a short notice, and the server refuses late applications. A new edition needs only new dates and texts.

![Closed state](screenshots/closed.webp)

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
