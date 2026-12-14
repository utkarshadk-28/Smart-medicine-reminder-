# Smart Medicine Reminder

A lightweight browser-based project prototype for organizing medicine schedules and displaying reminders at selected times.

## Features
- Add a medicine name and scheduled time.
- Optionally record dose instructions or personal notes.
- View and delete saved reminders.
- Store schedules in browser `localStorage`.
- Request optional browser notifications.
- Responsive layout for desktop and mobile.

## Built with
HTML · CSS · JavaScript · Browser Notifications API · localStorage

## Run locally
1. Clone or download this repository.
2. Open `index.html` in a modern browser.
3. Add a medicine name and scheduled time.
4. Select **Enable notifications** and grant permission.
5. Keep the page open so it can check the schedule.

For more reliable browser notification support, serve the files from localhost or HTTPS.

## How it works
The app saves reminder entries in the browser. A timer checks the current local time against saved schedules and displays an in-page or browser notification when a reminder is due.

## Important limitations
- This is an academic learning prototype, not a medical device.
- It does not recommend medicines, diagnose conditions, or determine doses.
- The page must remain open for reminders to trigger; it does not provide dependable background notifications after the browser closes.
- Data is stored only in the current browser and is not synced across devices.
- Do not commit real patient or personal medical data to this public repository.

## Project status
This repository contains a working implementation based on the project description previously shared by the author. It is not represented as a recovery of the original classroom source files.

## Author
**Utkarsha Doke**
