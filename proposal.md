# Dot Bookstore: Website Overhaul Proposal
Author: Saif Wael · Group <n> · 1 January 2027

## 1. Today’s site
The old site is a set of hand-edited pages: the book list is out of date, it is slow on phones, and customers cannot order or ask to be notified when a book is back.

ِsolved the comment 
My current lab page has a title, a short description and a “Notify me” email form. The audit found one failed check and two diagnostics:
1. **No meta description** (`<head>` of `index.html`): search engines have no summary of the page that I wrote.
2. **Largest Contentful Paint element, 870 ms:** this is within the good range, but should be watched as images are added.
3. **Two long main-thread tasks:** they did not lower the score (Total Blocking Time is 0 ms).

## 2. Lighthouse audit
Mobile audit of https://saif-wael.github.io/dot-bookstore-page/

| Category | Score | Top finding | Fix |
|---|---|---|---|
| Performance | 100 | LCP element, 870 ms; 2 long tasks (diagnostics only) | Keep the page light; check the source of the long tasks |
| Accessibility | 100 | No failed checks shown | Keep labels and add alt text to new images |
| Best Practices | 100 | No failed checks shown | Keep using HTTPS |
| SEO | 90 | No meta description (`index.html`) | Add `<meta name="description">` inside `<head>` |

![Lighthouse scores](images/lighthouse-before.png)

## 3. Goals
- Lighthouse Mobile Performance of 90 or higher, with Largest Contentful Paint under 2.5 s.
- Lighthouse Accessibility of 95 or higher, with alt text on every book cover.
- A customer can find a book and send a “Notify me” request on a phone in under one minute.

## 4. Proposed site
| Page / feature | Type | Why |
|---|---|---|
| About | Static | The content rarely changes. |
| Searchable catalogue | Full-stack | Books and availability change often. |
| “Notify me” form | Full-stack | Requests must be validated and stored. |

## 5. Tools
- Front end: HTML, CSS and JavaScript, hosted on GitHub Pages.
- Back end: a REST API (for example Node.js with Express), hosted separately because GitHub Pages serves only static files.
- Data: a relational database such as PostgreSQL.
- Quality and teamwork: Lighthouse, Git and GitHub.

## 6. Plan
- **Phase 1:** fast, accessible static pages (home and About) over HTTPS.
- **Phase 2:** database, API and searchable catalogue.
- **Phase 3:** “Notify me” form connected to the API. Online ordering comes later.

## 7. How we work
Each change starts on its own branch from an up-to-date `main`. The developer opens a pull request, and at least one other developer reviews it. The author fixes the comments, and the pull request is merged only after approval. Nobody pushes directly to `main`.

## 8. Risks
- **The catalogue goes out of date again.** Give the owner a simple way to update books, and agree who does it.
- **Customer contact details are exposed.** Collect only what is needed, validate input, and keep secrets out of the public repo.

## Part A answers
**1. Static or full-stack?** A static site sends the same ready-made files to every visitor, while a full-stack app has a front end, an API and a database that can store and change data. The About page fits a static site because it rarely changes. The catalogue fits full-stack because books and availability change and customers need to search current data. The “Notify me” form also needs a back end, because GitHub Pages cannot store the requests by itself.

**2. Three main problems on the old site.** First, the 7.8 s Largest Contentful Paint hurts phone users, who may leave before the page appears; I would resize and compress the 2.4 MB hero photo and use a modern format such as WebP. Second, light grey text and covers without alt text hurt people with low vision and screen reader users; I would increase the contrast and add descriptive alt text. Third, loading over http:// puts visitors at risk because data can be read or changed on the way; I would serve the site over HTTPS and redirect HTTP to it.

**3. Build order.** First, the team would build fast and accessible static pages, because they fix problems customers face now and need no back end. Second, it would build the database, API and catalogue, which solve the outdated book list. Third, it would add the “Notify me” form, since it depends on the API and on knowing which books are unavailable. Developers work on separate branches, pull the latest `main` regularly, and merge through reviewed pull requests, so conflicts are resolved without overwriting anyone’s work.
