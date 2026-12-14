# Smart Medicine Reminder

A small academic prototype for organizing medicine schedules. Users can add a medicine name, choose a reminder time, optionally enter dose/instruction notes, and receive a browser alert when the scheduled time arrives.

## Features
- Add and delete medicine reminders.
- Save schedule data in the browser with `localStorage`.
- Optional browser notifications (permission required).
- Responsive interface for desktop and mobile.
- No external API, account, or paid service required.

## Run locally
1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Add a medicine name and time.
4. Select **Enable notifications** and allow permission when prompted.
5. Keep the page open for reminders to be checked.

For best notification support, run on localhost or a secure HTTPS site. The browser may restrict notifications when opening a local file directly.

## Important limitations
- This is a learning prototype, not a medical device or clinical application.
- It does not recommend medicines or doses. Enter only schedules provided by a qualified healthcare professional.
- The page must remain open for reminders to trigger; it does not provide reliable background alerts after the browser is closed.
- Data is stored only in the current browser/device and is not synced or backed up.
- No real patient data should be committed to this public repository.

## Technology
HTML, CSS, JavaScript, browser Notifications API, and localStorage.

## Project status
A working prototype implementation based on the project description in the author's earlier academic/resume materials. It is not claimed to be the exact original classroom source code.
