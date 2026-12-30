# TaskFlow

TaskFlow is a personal task manager with a filterable list and a monthly calendar. Give a task a priority and due date, then select a day on the calendar to see what’s due.

## Features

- Create, edit, complete, and delete tasks.
- Filter by pending, completed, high priority, starred, or overdue.
- Track progress with dashboard statistics and switch between light and dark themes.
- Get planning suggestions for common goals. The assistant matches keywords to built-in responses and requires no AI service.

## Run a local demo

Use Node.js 22 or 24, npm, and Git. The commands below work in a macOS or Linux terminal. They copy only the application files into a separate demo folder so SQLite starts with an empty database.

```sh
git clone https://github.com/gimenar27/taskmanager.git
mkdir taskflow-demo
cd taskflow-demo
cp ../taskmanager/{index.html,server.js,package.json,package-lock.json} .
npm ci
```

Before starting, make these two changes in the demo copy of `server.js`:

1. Replace the entire `nodemailer.createTransport(...)` call with `nodemailer.createTransport({ jsonTransport: true })` to keep messages local.
2. Change `app.listen(PORT, () => {` to `app.listen(PORT, "127.0.0.1", () => {` to keep the server on your computer.

```sh
node server.js
```

Leave the terminal running and open **index.html** from the demo folder in your browser. [http://localhost:3000](http://localhost:3000) shows the API status. The dashboard lives in the HTML file.

Create a disposable account, sign in, and add a task with a due date. Select that date on the calendar to check that the task appears. Press **Ctrl+C** in the terminal to stop the server.

## How it works

| File | Purpose |
| --- | --- |
| `index.html` | Browser interface, styles, calendar, and planning suggestions |
| `server.js` | Express API for accounts and tasks, plus Nodemailer integration |
| `database.db` | SQLite storage created in the server’s working directory |

With email delivery configured, TaskFlow attempts to send a confirmation when you create a task. The reminder field is included in that message. It does not schedule a later email.

## Demo limitations

Use fictional data and a unique test password. The current server stores passwords in plain text and does not verify task ownership. Keep the demo local and exclude databases and credentials from any deployment.
