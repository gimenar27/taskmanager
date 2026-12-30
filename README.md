# TaskFlow

TaskFlow is a personal task manager with a filterable list and a monthly calendar. Give a task a priority and due date, then select a day on the calendar to see what’s due.

## Features

- Create, edit, complete, and delete tasks.
- Filter by pending, completed, high priority, starred, or overdue.
- Track progress with dashboard statistics and switch between light and dark themes.
- Get planning suggestions for common goals. The assistant matches keywords to built-in responses and requires no AI service.

## Run a local demo

Use Node.js 22 or 24, npm, and Git. Run these commands in a terminal. SQLite creates an empty database on first launch.

```sh
git clone https://github.com/gimenar27/taskmanager.git
cd taskmanager
npm ci
node server.js
```

Leave the terminal running and open **index.html** from the repository folder in your browser. [http://localhost:3000](http://localhost:3000) shows the API status. The dashboard lives in the HTML file.

Create a disposable account, sign in, and add a task with a due date. Select that date on the calendar to check that the task appears. Press **Ctrl+C** in the terminal to stop the server.

## How it works

| File | Purpose |
| --- | --- |
| `index.html` | Browser interface, styles, calendar, and planning suggestions |
| `server.js` | Express API for accounts and tasks, plus Nodemailer integration |
| `database.db` | SQLite storage created in the server’s working directory |

Email is off by default. To enable it, set `GMAIL_USER` and `GMAIL_APP_PASSWORD` in the server environment before starting Node. Use a new app password and keep it out of version control.

With email delivery configured, TaskFlow attempts to send a confirmation when you create a task. The reminder field is included in that message. It does not schedule a later email.

## Demo limitations

Use fictional data and a unique test password. The current server stores passwords in plain text and does not verify task ownership. Keep the demo local and exclude databases and credentials from any deployment.
