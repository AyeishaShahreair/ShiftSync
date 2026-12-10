<p align="center">
  <img src="img/logo.svg" alt="ShiftSync logo" width="72">
</p>

<h1 align="center">ShiftSync</h1>

<p align="center">
  <strong>Everyone's schedule, in sync.</strong><br>
  A staff availability scheduler that collects your team's weekly availability
  and shows managers the best times to schedule everyone.
</p>

<p align="center">
  <a href="https://shiftsync-99427.web.app"><strong>🌐 Live demo: shiftsync-99427.web.app</strong></a>
</p>

---

![Team overview heatmap](docs/screenshots/team-overview.png)

## About

Finding shift times that work for a whole team usually means a group chat full of
"I can do Tuesday after 2". ShiftSync replaces that:

1. **Employees** paint their week on a grid: green for times they'd *like* to work,
   red for times they *can't* work.
2. **Admins** see everyone's answers overlapped as a heatmap, so the best times
   stand out at a glance.

It's built with plain HTML, CSS, and JavaScript (no frameworks) on top of Firebase.

## Features

### For employees
- **Weekly availability grid**: Monday–Sunday, 6:00 AM – 10:00 PM, in 30-minute slots
- **Two paint modes**: *Preferred* (green) and *Definite conflict* (red); anything unpainted means "free if needed"
- **Click or click-and-drag** to paint many slots at once; click again to clear
- **Save and auto-load**: your availability is waiting for you next time you log in
- **Unsaved-changes reminder**, plus a warning before leaving the page

### For admins
- **Team heatmap**: each slot shows how many people prefer it, and darker green means more people
- **Conflict warnings**: slots where anyone can't work get a red outline and a ⚠ icon
- **Names on hover or tap**: see exactly who prefers, who's free, and who can't work
- **Employee filter**: show only the people you're scheduling
- **Best times**: the top time ranges with the most people and no conflicts

### Accounts and security
- Sign up with name, email, and password; **forgot-password** email link
- Two roles: **Employee** and **Admin**
- **Firestore security rules** make sure people can only edit their own availability,
  only admins can read everyone's, and nobody can make themselves an admin

### Design and accessibility
- Clean light-blue theme with the Inter font
- **Fully responsive**: works on phones, tablets, and desktops
- **Not color alone**: conflicts use stripes and an ✕ (or ⚠ on the heatmap)
- **Keyboard friendly**: Tab to any slot, press Enter to paint it
- Screen-reader labels on every slot, and animations turn off for people who prefer reduced motion

## Screenshots

| Login | My availability |
| --- | --- |
| ![Login page](docs/screenshots/login.png) | ![Employee availability grid](docs/screenshots/availability.png) |

<p align="center">
  <img src="docs/screenshots/mobile.png" alt="ShiftSync on a phone" width="300">
  <br><em>On a phone</em>
</p>

*(Screenshots use sample data.)*

## Built with

| | |
| --- | --- |
| **Front end** | HTML, CSS, and JavaScript (ES modules), with no frameworks and no build step |
| **Login** | Firebase Authentication (email and password) |
| **Database** | Cloud Firestore |
| **Hosting** | Firebase Hosting |
| **Font** | [Inter](https://fonts.google.com/specimen/Inter) |

## How it works

**Data model** (Cloud Firestore):

```
users/{userId}          → { name, email, role: "employee" | "admin", createdAt }
availability/{userId}   → { slots: { "mon-09:00": "preferred", "fri-17:30": "conflict", ... }, updatedAt }
```

- Every slot has an id made of its day and start time, like `mon-09:00`.
- Only green and red slots are saved. Unpainted slots are "free" by default, so they aren't stored.
- The admin heatmap loads every `availability` document and counts, for each slot,
  how many people chose "preferred", "free", or "conflict".

**Security**: [`firestore.rules`](firestore.rules) is enforced by the database itself,
so the rules apply even if someone edits the JavaScript in their browser.

## Project structure

```
shiftsync/
├── index.html           Login, sign up, and forgot password
├── availability.html    Employee availability grid
├── overview.html        Admin team heatmap
├── css/styles.css       All styling (theme colors are at the top)
├── img/logo.svg         The ShiftSync logo
├── js/
│   ├── config.js        ⚙️ Days, hours, and slot length: change the schedule here
│   ├── grid.js          Draws the weekly grid (used by both grid pages)
│   ├── availability.js  Painting, saving, and loading on the employee page
│   ├── overview.js      Heatmap, names popup, filter, and best times
│   ├── login.js         Log in, sign up, and reset password
│   ├── auth.js          Page protection (requireLogin) and log out
│   ├── layout.js        Nav bar and footer shared by every page
│   ├── database.js      All Firestore reads and writes
│   └── firebase.js      Connects to the Firebase project
├── firestore.rules      Database security rules
└── firebase.json        Firebase Hosting settings
```

## Run it yourself

### 1. Create a Firebase project
1. Go to the [Firebase console](https://console.firebase.google.com) and create a project (Google Analytics is not needed).
2. **Firestore Database** → *Create database* → Standard edition → *Start in production mode*.
3. **Firestore → Rules** → paste in the contents of [`firestore.rules`](firestore.rules) → *Publish*.
4. **Authentication** → *Get started* → enable **Email/Password**.
5. **Project settings** → *Your apps* → add a **Web app** (`</>`) and copy its `firebaseConfig`.

### 2. Connect the code
1. Clone this repository:
   ```bash
   git clone https://github.com/AyeishaShahreair/ShiftSync.git
   ```
2. Paste your `firebaseConfig` values into [`js/firebase.js`](js/firebase.js).
3. Put your project id in [`.firebaserc`](.firebaserc).

> The Firebase web config is safe to commit. It only says *which* project to use.
> What people can read and write is controlled by the security rules.

### 3. Run it locally
The pages use JavaScript modules, so they need to be served by a local web server
(opening the file directly won't work). The easiest option is the
[Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)
extension for VS Code: right-click `index.html` → **Open with Live Server**.

### 4. Make yourself an admin
Sign up in the app, then in the Firebase console open **Firestore → Data → users →
(your user)** and change `role` from `employee` to `admin`. Refresh the app and the
**Team overview** link appears.

### 5. Deploy
```bash
npm install -g firebase-tools
firebase login
firebase deploy --only hosting
```

## Customizing the schedule

Open [`js/config.js`](js/config.js) to change the days, the start and end times, or the
slot length. Both the employee grid and the admin heatmap update automatically:

```js
startTime: "06:00",
endTime: "22:00",
slotMinutes: 30,
```

## Ideas for the future

- **Teams**: let admins create teams with their own days and hours
- Export the best times to a calendar or spreadsheet
- Let admins add notes to a week (e.g. "holiday Monday")

## Author

**Ayeisha Shahreair**, University of Michigan
📧 [ayeisha.shahreair@gmail.com](mailto:ayeisha.shahreair@gmail.com)

© 2026 Ayeisha Shahreair
