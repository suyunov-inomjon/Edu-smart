# EDU SMART Presenter V4

Professional classroom interface update for the existing EDU SMART Firebase + Vercel project.

## Included in V4

- Single classroom menu; duplicate site hamburger and legacy toolbar are hidden while a presentation room is open.
- Compact room-code badge at the upper-left on teacher and student screens; tap it to open the QR code.
- Teacher presenter view with slide navigator, highlighted live slide, large active slide, and next-slide preview.
- Student clean slide view with a small room menu; students can leave without seeing teacher controls.
- Optional student self-browsing with swipe/keyboard/previous-next controls and a one-tap return to the teacher's live slide.
- Drawing tools in the teacher menu: pen, laser, point eraser, color, thickness, undo, redo, clear all, and close drawing mode.
- Drawing state is stored per slide and synchronized to students through Firebase Realtime Database.
- Fullscreen toggle does not force landscape orientation; the device can remain portrait or rotate naturally.
- Room code uses six uppercase letters/numbers to reduce accidental entry into another room.
- Teacher identity is checked against the session owner before restoring a saved host session.
- Student exit removes only that student's participant record; teacher end closes the room for everyone.
- Teacher inactivity warning and automatic room closure after 30 minutes without interaction. Activity updates the session timestamp for safe resume checks.
- Responsive layout for phones, tablets, computers, and classroom displays; native pinch zoom remains available on student slides.

## Deploy

Upload these files to the existing GitHub repository connected to Vercel, keeping the exact filenames:

- `index.html`
- `config.js`
- `database.rules.json`
- `README.md`

Commit to the `main` branch and wait for the Vercel Production deployment to show **Ready**. Then open the production domain and hard-refresh once.

## Firebase

`config.js` contains the public web-app configuration for the existing EDU SMART Firebase project. It is not a service-account key.

Apply `database.rules.json` in Firebase Realtime Database → Rules. Keep authenticated access; do not replace these rules with public read/write access. Google sign-in must be enabled for teachers, anonymous sign-in for students, and the Vercel production domain must be listed under Firebase Authentication → Settings → Authorized domains.

## File-format fidelity

- PDF: rendered page-by-page, preserving the original page design.
- PPTX: the current browser parser extracts text and limited images; it does **not** reproduce every PowerPoint font, layout, transition, animation, or shape exactly. Exporting PPTX to PDF before upload is the reliable way to preserve the original design.
- Legacy PPT: convert to PDF or PPTX before upload.

## Before a real lecture

Run a short two-device check: create a room as the teacher, join from a student phone, change slides, draw/erase/undo/redo, enable student self-browsing, return to the teacher slide, test fullscreen, remove a participant, and end the room. Verify the Vercel production domain is authorized in Firebase.
