# Join

Join is a shared Kanban board for managing tasks and the people assigned to them. Four developers built it as a multi-page web application.

## My contribution

I worked on **contact management**, including the contact list, detail view and mobile navigation. On a small screen, users can open a contact, edit its details and return to the list. The team integrated contacts with task assignments across the board.

**Demo data:** The board and contacts are shared, including in guest mode. Use fictional names and contact details when exploring the app.

## Screenshots

![Add contact form filled with fictional contact details](docs/screenshots/contact.webp)

![Empty Kanban board with four task columns](docs/screenshots/board.webp)

## Tech Stack

- HTML, CSS, JavaScript (Vanilla)
- Firebase (Realtime Database / Authentication)

## Features

- User registration & login (incl. guest login)
- Kanban board with columns: To Do, In Progress, Awaiting Feedback, Done
- Create, edit, and delete tasks
- Subtasks with progress indicator
- Drag & drop between columns (desktop)
- Real-time task search
- Contact management (add, edit, delete — deleting a contact also unassigns it from any tasks)
- Responsive design (from 320px, mobile-first)
- Time-based greeting message
- Dashboard with task overview
- Help / FAQ page
- Legal Notice & Privacy Policy

## Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/ChristianMulugeta/join-3187.git
   ```

2. Create a Firebase project at [firebase.google.com](https://firebase.google.com)

3. Copy `js/firebase/config.example.js` to `js/firebase/config.js` and fill in your Firebase Realtime Database URL (see `docs/database-setup.md` for the full walkthrough) – **never push `config.js` to the repository**, it's already excluded via `.gitignore`

4. Serve the project root with a local web server such as VS Code Live Server and open `index.html`. No build step is required.

## Project Structure

```
join-3187/
├── index.html          # Login / Landing page
├── pages/              # All other HTML pages
│   ├── board.html
│   ├── add-task.html
│   ├── contacts.html
│   ├── summary.html
│   ├── help.html
│   ├── imprint.html
│   └── privacy.html
├── css/                # Global and page-specific stylesheets
├── js/
│   ├── pages/          # One JS module per page
│   ├── components/     # Reusable UI components
│   ├── utils/          # Utility functions
│   └── firebase/       # Firebase config and database access
└── assets/
    ├── fonts/
    └── icons/
```

## Notes

- All users (incl. guest) share the same board and contacts
- Sensitive data (Firebase credentials etc.) must **not** be pushed to the repository
- Tested in: Chrome, Firefox, Safari, Edge (latest versions)

## Tech Decisions

- **Vanilla JS over a framework** — kept simple per project requirements, no build step needed
- **MPA over SPA** — each page is independent, no client-side routing required
- **Firebase Realtime Database over Firestore** — simpler API for this use case
- **CSS custom properties** — all design tokens (colors, spacing, typography) defined in `css/variables.css`
- **Avatar colors assigned by contact ID hash** — deterministic, same contact always gets the same color everywhere (contacts list, task cards, assigned-to dropdown)

## Team

| Name | Role |
|---|---|
| Christian Mulugeta | Developer · Contact management |
| Mahad Yussuf Nur | Developer |
| Louis Juchem | Developer |
| Angelo Pietsch | Developer |
