# Experts Live Saudi 2026

**One conference, two languages, and visitors who came for different reasons.**

![Demo Day](screenshots/demo-day.webp)

| | |
|---|---|
| **Event** | Experts Live Saudi 2026, a technology conference in Riyadh |
| **My role** | System design, back end, and building both sites from the supplied screens |
| **UI design** | Screens supplied by the client |
| **Users** | Speakers, startup founders, investors and the organisers |
| **Stack** | Next.js 16, TypeScript, PostgreSQL 16 |
| **Live** | [Call for speakers](https://global.expertslive.sa/speakerreg) · [Demo Day](https://experts-live-landing-page.vercel.app) |

<sub>The people and companies in the form screenshots are invented.</sub>

## The problem

The conference needed a call for speakers, and a page for its Demo Day, where startups pitch to investors.

- **Two languages with equal weight.** Arabic reads right to left and English left to right. Translating an English page is not enough: direction, fonts and line lengths all change.
- **Different visitors on one page.** A founder brings a pitch deck. An investor wants a seat. Showing both the same long form loses both.
- **Organisers who work in Excel.** They need the applications as a file they can open and sort, with Arabic names intact.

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

## Tested, fast and live

Google PageSpeed scores for the two live pages, out of 100:

| Page | Speed | Accessibility | Best practices |
|---|:---:|:---:|:---:|
| Demo Day, Arabic | **100** | **100** | **100** |
| Call for speakers, English | **100** | **100** | **100** |

<sub>Simulated mid-range phone with slow 4G, 1 January 2027. Scores move a little between runs. Run it yourself: [Demo Day](https://pagespeed.web.dev/analysis?form_factor=mobile&url=https%3A%2F%2Fexperts-live-landing-page.vercel.app%2Far), [call for speakers](https://pagespeed.web.dev/analysis?form_factor=mobile&url=https%3A%2F%2Fglobal.expertslive.sa%2Fspeakerreg%2Fen).</sub>

- **Tested under load:** before launch, the Demo Day form took over 1,000 applications a second on a small test server (2 processor cores), and none were lost.
- **Tested for accessibility:** an automated check found no problems in either language, on desktop or phone.
- **Deployed:** the call for speakers runs on the event's own domain, and Demo Day on Vercel.

[See the engineering decisions and what each one costs →](engineering.md)

---

**Planning something for visitors in two languages?** [Tell me who they are and what each one needs](mailto:mohamed.abdullah.swe@gmail.com).

[← All projects](../../README.md)
