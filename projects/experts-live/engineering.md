# Experts Live Saudi 2026: how the system is designed

**The decisions behind the two sites, and what each one costs.** The [short version](README.md) covers what they do.

## Engineering decisions

| Decision | The simpler option, and where it breaks | What this design costs |
|---|---|---|
| **Each language has its own address**, with the direction set by the server | Switching the text in the browser. The page flashes in the wrong direction, and search engines see one language | Every text is written twice, in matching files |
| **One form that changes with the visitor** | Two separate forms, with the same contact fields and checks maintained twice | The form has to know which fields belong to whom |
| **One applications table**: shared columns for contact details, and a flexible part for the rest | A table for each type of visitor, and then a third one for the next type | The database checks the shared columns, and the code checks the flexible part |
| **One set of rules for the browser and the server** | Writing the checks twice. Sooner or later they disagree | Both sides must use the same language, here TypeScript |
| **Store a scrambled form of the visitor's address** | Keeping the real IP address, which is personal data nobody needs | It can show repeats, and cannot show who |

## How it is built

- One set of validation rules shared by the browser and the server
- Pages are prepared in advance, so they open fast
- Styles are written from design tokens, with no UI library
- Fonts are hosted with the site, for Arabic and Latin
- Forms work with the keyboard and with screen readers
- A hidden trap field, a size limit and a limit on repeated requests
- Visitor addresses are stored only as a salted hash

---

[← Back to Experts Live Saudi 2026](README.md) · [All projects](../../README.md)
