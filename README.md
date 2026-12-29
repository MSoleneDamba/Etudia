# Etudia
A Netflix-style study app built in C: courses as seasons, chapters as episodes, quizzes, progress saving, and Code Quest practice labs.
# 🎬 Study Series Style App

> **Your courses, as a series.** Turn course notes into a Netflix-style series: watch episodes, learn with visual explanation videos, and practice with a coding game.

Etudia was built for **Seneca Polytechnic — IPC144: Introduction to Programming Using C**. Instead of reading 59 pages of notes like a document, you watch them like a show: every course is a season, every chapter is an episode.

## ✨ Features

- **Netflix-style interface** — black home screen, hero banner, scrolling rows, Continue Watching with the red progress bar
- **Episodes** — Weeks 1–14 of IPC144, each with a summary, key points, a mini-quiz and review questions
- **Explanation videos** — a detailed visual episode for every chapter (81 concepts), with animated scenes, English narration and subtitles
- **Code Quest** 🎮 — a Netflix Games-style learning game: 42 lab-style practice problems (3 per week). Read the lab specification, write real C code, press **Run**, and pass when your output matches
- **Hints that teach** — when your code doesn't run, the game explains the error in plain English and gives progressive hints until your code is correct
- **Progress saved** — watched episodes, quiz scores, stars and XP are remembered

## 🕹️ How Code Quest works

1. Read the problem, like a real IPC144 lab: Learning Outcomes, Problem, Input/Output Format, Sample Runs, Requirements
2. Write your C solution in the editor
3. Press **Run** — your code actually executes and is tested
4. Pass all tests to earn stars ⭐ and XP, and unlock the next level

## 🛠️ Built with

- Web app with a Netflix-style interface
- In-browser C interpreter for the coding game (printf, scanf, loops, arrays, functions, strings, structures, pointers, files)
- Course content from Seneca Learn weekly schedule and the [IPC144 course notes](https://seneca-scpa.github.io/Introduction-To-Programming/)

## 💻 The C version

A console version of this app can be built in C, following the IPC144 path:

| App part | C concept | IPC144 week |
|---|---|---|
| Course and episode data | Structures | Week 10 |
| Home screen and rows | printf, loops | Weeks 2–4 |
| Playing an episode | Functions, pointers | Weeks 6, 11 |
| Saving progress | Files | Week 12 |
| Quiz and Code Quest | Arrays, strings, selection | Weeks 3, 5, 9 |
| Growing course list | Dynamic memory | Week 12 |

Compile and run:

```bash
gcc study_series.c -o study_series
./study_series
```

## 📸 Screenshots

_Add screenshots of the home screen, an explanation video, and a Code Quest lab here._

## 👩🏾‍💻 Author

**Solène Socko Damba** — Seneca Polytechnic, Newnham Campus, Toronto

Made delicately in Toronto 🤍
