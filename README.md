# Deep Focus Studio

**Attention Studio · Personal Productivity Collection**
Take control of your time. Protect your attention. Build better routines.

Deep Focus Studio is a quiet workspace for doing one thing at a time: a focus timer, tasks and projects, a distraction inbox, and a history of your sessions. It is one file, `deep-focus-studio.html`, which you open in your web browser. It needs no installation, account or internet connection.

---

## Getting started

1. Save `deep-focus-studio.html` somewhere easy to find, for example your Documents folder.
2. Double-click it. It opens in your default browser.
3. The welcome guide asks for your preferred focus length (25, 50 or 90 minutes) and offers **sample data** so you can see a filled-in app first. Sample entries are labelled “Sample” and can be removed in one click.
4. Bookmark the page so you open the same file each time. Your data belongs to this file in this browser (see “Your data and backups” below).

Supported browsers: recent versions of Chrome, Edge, Firefox and Safari on desktop, tablet or phone.

---

## User guide

### Dashboard
Today at a glance:
- The timer, with a start button.
- Today’s focus time against your daily target, and today’s session count.
- Tasks completed today and tasks still pending.
- **Today’s priorities**: up to five starred tasks. Use **Plan today** to choose them. The list starts fresh each day.
- **Upcoming tasks**: overdue and due in the next 7 days.
- A **weekly focus trend** chart, your **active project**, and your **recent sessions**.

### Focus Timer
- Choose **Focus**, **Short break** or **Long break**.
- Focus presets are **25**, **50** and **90 minutes**, or **Custom** for 1 to 240 minutes. Break lengths come from Settings and can be changed for a single break.
- Buttons: **Start**, **Pause**, **Resume**, **End & save** (stop early and keep the time you focused) and **Reset** (discard the run; asks first if you’ve focused for a minute or more).
- Choose the **task** and **project** you’re working on, and write **session notes**. Both are saved with the session.
- After a focus session you’ll see a short summary where you can add notes or mark the task done.
- A long break comes after every 4 completed focus sessions. You can change the number in Settings.
- **Focus mode** hides everything except the timer and your notes. Press **Esc** to leave it.
- While a session runs, the time left appears in the sidebar (on phones, in the top bar) and in the browser tab title.
- Keyboard shortcuts: **Space** starts or pauses, **D** captures a distraction, **F** turns focus mode on or off.

**Accuracy.** The timer works from the clock time when you pressed Start, not by counting seconds. It stays correct when the tab is in the background, the computer sleeps, or you reload the page. If the app was closed while a session ran out, the session is saved with its real end time the next time you open it.

**When a session ends**, a message appears in the app. You can also choose a chime and desktop notifications (Settings → Notifications). Browsers slow down background tabs, so the chime or notification can arrive up to about a minute late in a tab you haven’t looked at for a while. The recorded time is still exact.

### Tasks
Create, edit, delete and complete tasks. Each task can have a priority (high, medium, low), a status (to do, in progress, done), a due date, a description, a category and a project.
- Type in the box at the top and press Enter to add a task quickly.
- Filter by status (including Today’s priorities and Overdue), priority, category and project. Search titles, descriptions and categories. Sort by due date, priority or newest.
- ▶ starts a focus session on a task. ★ adds it to today’s priorities.

### Projects
Each project has a name, description, start date, target date and status (planning, active, on hold, completed).
- **Completion** is the share of the project’s tasks that are done.
- Open a project to see and add its tasks, and its focus sessions.
- ★ pins a project as your active project on the dashboard. Otherwise the dashboard shows the project you focused on most recently.
- When you delete a project, you choose whether to keep its tasks or delete them too.

### Distraction Inbox
When a thought pulls at you mid-session, such as “reply to an email” or “look something up”, capture it instead of acting on it:
- Press **D** anywhere in the app.
- Use the inbox button beside the running timer.
- Or type it in the box on the timer page.

Captures are linked to the session you were in. Afterwards, review them: **Make task** (turns it into a task, pre-filled), **Done**, **Dismiss**, edit or delete. Filter by status, and clear done and dismissed items in one step.

### Focus History
Every recorded session, grouped by day. Each shows the time, duration, task, project, notes, any distractions captured, and whether it was **completed** or **ended early**.
- Filter by date range, project and status. Search notes, tasks and projects.
- Edit a session’s task, project and notes, or delete it. Undo is available.
- **Log a session** adds focus time done away from the timer. Logged sessions are marked “Logged manually”.
- Sessions shorter than one minute aren’t saved.

### Insights
For the last 7, 30 or 90 days, each compared with the previous period:
- Total focus hours, daily average (also per day you focused), weekly average, number of sessions, completion rate and average session length.
- Focus time per day, weekly totals for 12 weeks, and completion rate by week.
- **When you focus most**: focus time by time of day and by day of the week.
- **Focus time by project** and **most-focused tasks**.

Insights measure time on the timer only. They don’t judge how much you got done or how well.

### Settings
- **Timer:** focus, short and long break lengths, how many sessions before a long break, a daily focus target, and whether breaks and the next focus session start automatically.
- **Notifications:** chime on or off, volume, a test button, and desktop notifications.
- Theme (light, dark or match your device), five colour palettes (white, light pink, light purple, light sage and light teal), page tips and the welcome guide.
- Backup and restore, sample data, and reset.

---

## Feature summary

- Timer with 25, 50 and 90-minute presets, custom lengths, short and long breaks, and pause, resume, end & save and reset
- Time based on clock timestamps: accurate in background tabs, during sleep and across reloads
- Completion message, optional chime (built in, no sound files) and optional desktop notification
- Focus mode, keyboard shortcuts, live countdown in the sidebar and browser tab
- Tasks with priority, status, due date, description, category and project; search, filters, sorting and quick add
- Daily priorities (up to five) that reset each day
- Projects with dates, status, task lists, completion percentage and focus time
- Distraction inbox you can reach from anywhere during a session, linked to sessions, with review and convert-to-task
- Focus history with filters, search, editing and manual logging
- Insights: totals, averages, completion rate, time-of-day and weekday patterns, by project and by task, 12-week trends
- Light and dark themes, responsive from phone to desktop, full keyboard support, screen-reader labels
- Optional, clearly labelled sample data; JSON backup and restore (replace or merge); reset with typed confirmation; undo after deleting
- Works offline from a single file. No accounts, tracking, analytics or network requests.

---

## Your data and backups

**Where it’s stored.** Everything you enter is saved inside your browser on this device, in the browser’s built-in database (IndexedDB). If that isn’t available, the app uses the browser’s local storage instead. Settings → Your data shows which one is in use. Nothing is ever sent over the internet.

**When data can be lost.**
- Clearing your browser’s history or site data can delete it.
- Private or incognito windows delete it when closed.
- Another browser, another device or another user profile won’t see it.
- Moving or renaming the HTML file may make some browsers treat it as a new app with no data.
- If the browser blocks storage entirely, a warning appears at the top of every page. Your work then lasts only until you close the tab.

**Back up regularly.** Go to Settings → **Export backup**. A file named like `attention-studio-deep-focus-studio-backup-2026-12-07.json` is saved to your downloads folder. Keep it somewhere safe. The app shows your last backup date and reminds you if it has been more than two weeks. A timer that is running isn’t included in backups.

**Restoring or moving to another device.** Open Deep Focus Studio on the new browser or device, go to Settings → **Import backup** and choose your file. You’ll see what the file contains before anything changes. Then pick:
- **Replace**: your current data is replaced with the backup.
- **Merge**: the backup is added to what’s there. Where the same record is in both, the most recently edited version is kept.

Files from other apps, including other Attention Studio apps, and damaged files are rejected without changing anything. Finish or reset the timer before importing.

**Starting over.** Settings → **Reset all data** deletes everything after you type “Deep Focus Studio” to confirm.
