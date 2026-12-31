# 📚 Illini Scheduler

An unofficial course planner for students at the University of Illinois Urbana-Champaign. Search courses, compare professors, check your degree progress, and build a schedule in your browser.

**[Open the planner](https://illini-scheduler.github.io/illini-scheduler/)**

## ✨ What you can do

**Search courses** by code, title, nickname, professor, or CRN.

**Compare professors** using grade distributions, GPA, Rate My Professors ratings, teaching awards, and student reviews.

**Find gen eds** that cover every category you pick.

**Track your degree** against majors, minors, and LAS certificates, with AP, IB, SAT, and ACT credit counted.

**Plan four years** term by term, with warnings about prerequisites.

**Build schedules** without time conflicts, ranked by your preferences. Lock sections, check finals week, export to your calendar, and get bus and bike directions.

## 🧩 Our projects

### [illini-scheduler](https://github.com/illini-scheduler/illini-scheduler)
The web app, plus an HTTP API and an MCP server. Built with Next.js, TypeScript, Tailwind, and Supabase.

### [data](https://github.com/illini-scheduler/data)
The Python pipeline behind the planner. Every night it reads public course, professor, GPA, exam, map, and bus data, checks it, and exports JSON. If any step fails, the site keeps the last good data.

### [archive](https://github.com/illini-scheduler/archive)
A public record of UIUC classes by term, starting with Summer 2026. It covers courses, sections, instructors, average GPAs, and degree requirements. The CSV files open in Excel or Google Sheets and update monthly.

### [.github](https://github.com/illini-scheduler/.github)
This organization profile.

## Use it with your AI app

Our MCP server lets apps such as Claude, ChatGPT, and Cursor search courses, find gen eds, and build schedules.

```bash
npx -y illini-scheduler-mcp
```

[MCP
