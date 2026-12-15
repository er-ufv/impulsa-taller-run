# Taller RUN · Proyecto IMPULSA

Self-contained web activity in Spanish for a 40-minute soft-skills workshop (Motivation and Emotion, ESIC University). First-year Psychology students run it for Computer Science students. Participants open it on their phones via QR code, answer a pre-test, work through four blocks (TARGET: goal setting · LAUNCH: initiative · CONNECT: team commitment · REBOOT: attributional reframing), write a personal "commit", answer a post-test and download a PDF with their answers and feedback.

- `index.html` is the whole app (jsPDF 2.5.1 and qrcode-generator 1.4.4 are embedded). No build step, no server.
- Projector mode: `index.html?modo=proyector` (← → change slide · Space: timer · R: reveal).
- Optional anonymous data collection: a Google Sheet with an Apps Script web app (`google/`, set `SCRIPT_URL`) or a Google Form (`INSTRUCCIONES_FORM.md`, set `PREFILLED_URL`). Only the anonymous code, the 1–7 items and numeric indicators are sent; free-text answers stay on the device.
- Progress is kept in the browser's localStorage, so a reload does not lose answers.

Code: MIT License. Content: CC BY-NC-SA 4.0 — Eduar Ramírez and the first-year Psychology students of the IMPULSA project.
