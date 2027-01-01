# Mohamed Abdullah

**Software engineer. I design systems around how people work, then build and run them.**

Every system starts as someone's problem: a student who travels to another city to ask if a device is free, or a company about to pay for a new website with every business it starts. I work out the rules first, turn them into a system design the client can read, and then build it: data model, business logic, back end, a working interface, tests and the live server.

I also teach full-stack Laravel to about 20 students. Based in Egypt, working in Arabic and English.

[Selected work](#selected-work) · [How I work](#how-i-work) · [How I use AI](#how-i-use-ai) · [Skills](#skills) · [Contact](#contact)

## Selected work

Each project has a two-minute version for clients and an engineering page with the decisions and their cost. Client code stays private. In these three, the client supplied the screen designs, and I designed the system behind them and built it.

**All of it is live and measured.** The pages I tested score 99 or 100 for speed on Google PageSpeed, on a simulated phone (1 January 2027). Each project page has its scores, its tests and how it is deployed.

<table>
<tr>
<td width="50%" valign="top">
<a href="projects/pharmacy-booking/README.md"><img src="projects/pharmacy-booking/screenshots/cover.webp" alt="Catalog of lab devices in the Pharmacy Booking system"></a>
<h3><a href="projects/pharmacy-booking/README.md">Pharmacy Booking</a></h3>
<p><b>Problem:</b> students traveled to the faculty just to ask whether a lab device existed, was free, and what it cost. Some trips were wasted.</p>
<p><b>Solution:</b> they see availability and prices from home, reserve a time, and arrive with an invoice that staff can check in the system.</p>
<p><sub>Concurrency · Pricing rules · Laravel 13 · MySQL</sub><br><a href="projects/pharmacy-booking/README.md">Overview</a> · <a href="projects/pharmacy-booking/engineering.md">Engineering</a> · <a href="https://pharmacyzued.com">Live</a></p>
</td>
<td width="50%" valign="top">
<a href="projects/martians/README.md"><img src="projects/martians/screenshots/home.webp" alt="Martians home page"></a>
<h3><a href="projects/martians/README.md">Martians</a></h3>
<p><b>Problem:</b> a company plans several businesses, and each one would need its own website, domain, server and admin.</p>
<p><b>Solution:</b> one platform where every business is a solution under the parent company. The team adds, edits or pauses it from one admin.</p>
<p><sub>Platform architecture · Caching · Laravel 12 · Filament 5</sub><br><a href="projects/martians/README.md">Overview</a> · <a href="projects/martians/engineering.md">Engineering</a> · <a href="https://martians.group">Live</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="projects/experts-live/README.md"><img src="projects/experts-live/screenshots/demo-day.webp" alt="Experts Live Saudi Demo Day page"></a>
</td>
<td width="50%" valign="top">
<h3><a href="projects/experts-live/README.md">Experts Live Saudi 2026</a></h3>
<p><b>Problem:</b> a conference in Riyadh has speakers, founders and investors, in two languages, and each wants something different.</p>
<p><b>Solution:</b> two event sites, Arabic and English, where founders and investors each see only their own fields and the organisers get one clean list.</p>
<p><sub>Arabic and English · Next.js 16 · TypeScript · PostgreSQL</sub><br><a href="projects/experts-live/README.md">Overview</a> · <a href="projects/experts-live/engineering.md">Engineering</a></p>
</td>
</tr>
</table>

### Team work: Tawwaq

A platform by ZAT that takes a real-estate project in Saudi Arabia from a first request to a file that is ready for financing. I worked on it as a software engineer in an AI-first team: I worked out the rules and the edge cases, directed the AI that wrote the code, and reviewed the result. 30 of my pull requests were merged.

<sub>TypeScript · NestJS 11 · Next.js 15 · PostgreSQL 17</sub><br>
[My part in the project](projects/tawwaq/README.md)

## How I work

You see the system on paper before I write code, while a change still costs a conversation.

| Step | What happens | What you have at the end |
|---|---|---|
| **1. Understand** | We go through who does what today, and which mistakes cost money or trust | A list of users, rules and exceptions |
| **2. Design** | I map the workflow, the data model and the business rules, and explain the trade-offs | A system design preview to approve |
| **3. Build** | I work in small reviewed changes, starting with the riskiest part. Your screen designs become working pages | A working version you can try |
| **4. Prove** | Automated tests cover the rules that matter: prices, availability, permissions | Tests that run on every change |
| **5. Launch** | I set up the server, deploy, and document how the team uses the system | A live system and a guide for it |

## How I use AI

AI tools are part of my daily work. They make me faster at writing, testing and reviewing code. What makes the result hold up is the engineering around them:

- **The system design comes first.** I decide the data model, the boundaries and the rules, and the tools work inside them.
- **Nothing ships on trust.** Code goes through review, automated tests and a security audit, whoever wrote it.
- **The responsibility is mine.** I answer for what goes live.

## Skills

| Area | What I use |
|---|---|
| **System design** | Data modelling, workflows and states, transactions and locking, caching, access control |
| **Foundations** | Data structures, object-oriented design, databases and SQL, operating systems, computer architecture |
| **Back end** | PHP, Laravel, Filament, MySQL, MariaDB, PostgreSQL |
| **Front end** | HTML, CSS, JavaScript, TypeScript, Next.js, Tailwind CSS, Alpine.js, building supplied designs in Arabic and English |
| **Delivery** | Git, GitHub Actions, Pest, Linux hosting, deployment |

## Contact

- **You need a system:** tell me what your team does by hand today. I will reply with how I would approach it.
- **You want to learn:** tell me your level and what you want to build.

[Email](mailto:mohamed.abdullah.swe@gmail.com) · [LinkedIn](https://linkedin.com/in/mohamed-abdullah-1890b02ab)
