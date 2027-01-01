# Martians: team guide

**Every screen the team uses to run the site.** Applicants and partners in the screenshots are invented.

## Admin panel

The panel is built with Filament and carries the site's own identity: the same dark space background with moving stars, the brand blues, and orange kept for the save buttons. It follows the light or dark setting of the device, and the account menu switches it.

![Sign in](screenshots/admin-login.webp)

| Section | In one line |
|---|---|
| [Applications](#applications) | Everyone who applied to Launchpad, and where each one stands |
| [Pages](#pages) | The texts and visibility of every page section |
| [Services](#services) | What the company offers, and a page for each service |
| [Solutions](#solutions) | Products such as Launchpad, with their programs |
| [Partners](#partners-and-partner-categories) | Partner companies, their pages and their categories |
| [Media posts](#media-posts) | Photos, videos and news |
| [Community](#community) | The community page and its tracks |
| [Site settings](#site-settings) | Company details and every label on the site |

Three things work the same everywhere:

- **Saving is publishing.** The site shows the change at once.
- **Hiding is not deleting.** Every item and section has a switch for showing it on the site.
- **Order is drag and drop** in lists, or a number in the form.

### Applications

The menu badge counts the new ones.

- Search by name, phone or email
- Filter by status, education, governorate, field of interest, or the last 7 days
- Change the status from the list: **New → Contacted → Accepted** or **Declined**
- **Download CSV** exports what the table shows now, with the filters applied, and opens correctly in Excel with Arabic names

![Applications](screenshots/admin-applications.webp)

Opening an application shows the full answer: contact details, education, skills, the reason for joining and when the applicant agreed to be contacted. What the applicant wrote cannot be edited, only the review status.

![One application](screenshots/admin-application.webp)

### Pages

19 sections, grouped by page. The list shows which ones are visible and which still have the default text.

| Page | Sections |
|---|---|
| **Home** | Menu and header button, solution pages, hero, about, services, solutions, partners, media, contact |
| **Launchpad** | Menu and header button, hero, how it works, programs, internships, why choose us, FAQ, application form, footer |
| **Privacy** | Privacy policy |

![Pages](screenshots/admin-pages.webp)

Inside a section the team edits its texts and lists, hides it, opens the page with **View page**, or brings back the original with **Reset to default**. Hiding the application form also closes applications on the server.

| A section | Questions and answers |
|---|---|
| ![Hero section](screenshots/admin-page-hero.webp) | ![FAQ section](screenshots/admin-page-faq.webp) |

### Services

- Title, page address, a short line for cards and search, and an icon from a fixed set
- The page text in a small editor: bold, italic, lists and links. Styles pasted from Word are removed
- Sub-services, each with an optional line and link
- Switches for the site and for the home page

| List | One service |
|---|---|
| ![Services](screenshots/admin-services.webp) | ![Edit service](screenshots/admin-service-edit.webp) |

### Solutions

Each solution has a name, tagline, summary, logo and a status: live, or coming soon. Launchpad also has its programs here, with code, level, duration, description and skills. Other solutions have features and questions.

![Edit solution](screenshots/admin-solution-edit.webp)

### Partners and partner categories

- Logo by upload or by link. White margins are cut automatically, and a small logo gets a warning
- Short description for the card, longer text for the partner's page
- Type of partnership, the year it started, and cards for "what we deliver together"
- One partner can be featured in the site menu. Choosing a new one clears the old one
- Categories become the filters on the partners page

| List | One partner |
|---|---|
| ![Partners](screenshots/admin-partners.webp) | ![Edit partner](screenshots/admin-partner-edit.webp) |

### Media posts

Three kinds: photo, video or text. Photos are uploaded or linked, and videos come from YouTube, Vimeo or an MP4 link. The three newest posts show on the home page and in the menu.

![New media post](screenshots/admin-media-new.webp)

### Community

**Community settings** has one tab for each part of the page: general, menu panel, hero, why, different, tracks, audiences, activities, partners and join. Group links turn into QR codes by themselves. **Tracks** holds the community tracks, who each one is for and its services.

| Community settings | Tracks |
|---|---|
| ![Community settings](screenshots/admin-community.webp) | ![Tracks](screenshots/admin-tracks.webp) |

### Site settings

- **Company:** name, tagline and copyright year
- **Contact:** phone, WhatsApp, email and address. An empty one is hidden on the site
- **Social links:** Facebook, Instagram, LinkedIn, TikTok and YouTube
- **Every label on the site**, grouped by area: general, services, solutions, partners, media, Launchpad and search titles
- **Forms:** field labels, help texts, error messages and the message after sending

| Company and contact | Form messages |
|---|---|
| ![Site settings](screenshots/admin-settings.webp) | ![Form messages](screenshots/admin-settings-forms.webp) |

### Common tasks

| Task | Where |
|---|---|
| Change the home page headline | Pages → Hero |
| Close applications | Pages → Application form → turn off **Show this section** |
| Follow new applicants | Applications → filter by New |
| Add a service | Services → New service |
| Add a partner | Partners → New partner |
| Change a form error message | Site settings → Forms |

---

[← Back to Martians](README.md) · [All projects](../../README.md)
