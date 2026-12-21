# AGENTS.md

This public repository is Carlos's personal portfolio: one page in plain HTML, CSS and JavaScript, published with
GitHub Pages (see `README.md`). Anything committed here is public. This file tells Codex how to review pull requests
here (added 21/12/2026). Write every review comment in English.

## Code Review Rules

Flag a finding as P0 or P1 only when it is a serious, real risk from the lists below; anything else is a short
suggestion and never blocks. A review approves nothing: Carlos merges.

### Blocks: nothing private goes public

- Personal data beyond what the page already shows on purpose (the contact e-mail and the GitHub link): a phone
  number, home address, school schedule, documents (CPF, RG), birth date, or photos and names of other people.
- A key, token or password for any service (for example a form or e-mail service key), in any file.
- Data, screenshots, client names or internal details of the company where Carlos works or of any client project.
  Describing the work in general words is fine.

### Blocks: claims that are not true

- A number or claim presented as fact without a source: users, customers, revenue, ratings, testimonials or results
  of Ficou Fera or of any project.

### Blocks: the page stops working or tracks visitors

- The contact form sending data anywhere (a server, a form service, an e-mail API) without the page telling the
  visitor where it goes. Today it only shows a confirmation and sends nothing.
- A tracking or analytics script, or any third-party script other than the Google Fonts already in use.
- A change that breaks the page: a script error on load, a broken section link or an image that no longer loads.

### Suggestions only (never P0/P1)

- External links with `target="_blank"` should carry `rel="noopener noreferrer"`.
- Accessibility (alt text, contrast, focus), wording, naming and style.
