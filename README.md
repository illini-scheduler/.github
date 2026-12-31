# 📚 Illini Scheduler

An unofficial course planner for students at the University of Illinois Urbana-Champaign. Search courses, compare professors, check your degree progress, and build a schedule in your browser.

🌐 **[Open the planner](https://illini-scheduler.github.io/illini-scheduler/)**

## ✨ What you can do

🔎 **Search courses** by code, title, nickname, professor, or CRN.

📊 **Compare professors** using grade distributions, GPA, Rate My Professors ratings, teaching awards, and student reviews.

🎯 **Find gen eds** that cover every category you pick.

✅ **Track your degree** against majors, minors, and LAS certificates, with AP, IB, SAT, and ACT credit counted.

🗓️ **Plan four years** term by term, with warnings about prerequisites.

⚡ **Build schedules** without time conflicts, ranked by your preferences. Lock sections, check finals week, export to your calendar, and get bus and bike directions.

## 🧩 Our projects

### 🖥️ [illini-scheduler](https://github.com/illini-scheduler/illini-scheduler)
The web app, plus an HTTP API and an MCP server. Built with Next.js, TypeScript, Tailwind, and Supabase.

### ⚙️ [data](https://github.com/illini-scheduler/data)
The Python pipeline behind the planner. Every night it reads public course, professor, GPA, exam, map, and bus data, checks it, and exports JSON. If any step fails, the site keeps the last good data.

### 🗄️ [archive](https://github.com/illini-scheduler/archive)
A public record of UIUC classes by term, starting with Summer 2026. It covers courses, sections, instructors, average GPAs, and degree requirements. The CSV files open in Excel or Google Sheets and update monthly.

### 🏠 [.github](https://github.com/illini-scheduler/.github)
This organization profile.

## 🤖 Use it with your AI app

Our MCP server lets apps such as Claude, ChatGPT, and Cursor search courses, find gen eds, and build schedules.

```bash
npx -y illini-scheduler-mcp
```

📖 [MCP setup guide](https://github.com/illini-scheduler/illini-scheduler/blob/main/mcp/README.md) and [API docs](https://github.com/illini-scheduler/illini-scheduler/blob/main/docs/API.md)

## 🚀 Run it locally

You need Node.js 20 or newer, git, make, and bash. On Windows, use Git Bash or WSL.

```bash
git clone https://github.com/illini-scheduler/illini-scheduler
cd illini-scheduler
(cd web && npm ci) && (cd mcp && npm ci)
make data
make build
make serve
```

Then open `localhost:4173`.

📖 [Project README](https://github.com/illini-scheduler/illini-scheduler#readme)

## 🤝 Contributing

Create a branch for your change and open a pull request. It merges into `main` after checks pass.

📖 [Contributing guide](https://github.com/illini-scheduler/illini-scheduler/blob/main/CONTRIBUTING.md)

## 🔒 Privacy

You can plan without signing in, and your plans stay in your browser. Posting a review requires an Illinois sign in. A few features, such as live bus times, send limited data.

## 📄 License and disclaimer

The app's code uses the MIT license. Data keeps the terms of its original sources.

Illini Scheduler is not affiliated with the University of Illinois. Data may be out of date, so confirm sections, seats, and restrictions in Self Service before you register.
