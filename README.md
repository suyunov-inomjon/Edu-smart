# EDU SMART Presenter V3

## Included
- Teacher slide navigator with active slide highlighted and quick jump.
- Student clean slide-only view.
- Fullscreen presentation view (browser/device support permitting).
- Teacher menu opened by tapping the presentation stage.
- Laser pointer and marker overlay synchronized through Firebase session state.
- Per-slide drawing history, undo, eraser (removes the latest stroke), clear all, and close drawing mode.
- Poll and Q&A blocks hidden from the presentation room.
- Teacher exit closes the live room; student exit removes their participant record.

## Deploy
Upload `index.html`, `config.js`, and `database.rules.json` to the existing Vercel-connected GitHub repository (keep the same filenames), then wait for Vercel deployment.

## Firebase
The app writes drawing state to the session record (`drawings`, `liveInk`, `laser`). The session owner must be allowed to update their session record. Students need authenticated read access to the session record and permission to write their own participant record. Review and test the RTDB rules in a disposable session before publishing. Do not use broad public read/write rules.

## Important limitations
- Browser fullscreen and orientation locking require a user gesture and vary by mobile browser.
- Marker strokes are synchronized during drawing and saved per slide. The laser pointer position is transient.
- The current in-browser PPTX parser extracts text and some images; it does not preserve all PowerPoint layouts, fonts, transitions, or animations. For faithful PPT/PPTX rendering, convert slides to PDF using a server-side office renderer before presenting. PDF page rendering preserves the page appearance.
 - Test with two authenticated devices before using in a live lecture.

