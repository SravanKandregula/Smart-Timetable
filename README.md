# Smart Timetable

A lightweight HTML/CSS/JS campus timetable interface with role-based views for admins, faculty, and students.

## Features

- Landing page with login and sign-up modals
- Role-based portals: `admin.html`, `faculty.html`, `student.html`, and `timetable.html`
- Built-in demo accounts and sample room/schedule data in `script.js`
- Placeholder Firebase configuration ready to be replaced with your own project keys

## Demo Accounts

Configured in `script.js` (`MOCK_USERS`):

- **Student:** `student@test.com`
- **Faculty:** `faculty@test.com`
- **Admin:** `admin@test.com`

## Getting Started

Open `index.html` directly in a browser, or serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

### Connecting Firebase

To hook up a live Firebase project, replace the placeholder values in `firebaseConfig` at the top of `script.js`:

```js
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  appId: "YOUR_APP_ID"
};
```

## Project Files

- `index.html` — landing page and authentication modals
- `admin.html`, `faculty.html`, `student.html` — role-specific views
- `timetable.html` — timetable view
- `script.js` — configuration, demo accounts, room data, and default schedule
- `style.css` — styling and glass-panel layout
