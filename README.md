# Tiffin break

Games and tools I built when class was out.

Nobody asked for any of these. They are all free, none of them wants an account, and most of them still work when the internet doesn't. The code lives in private repos, so here are the screenshots, the links, and the part that was hard. The homework is in [exercises](https://github.com/arundada9000/exercises).

**Games**

| Play | The question it started from |
| --- | --- |
| [Easy Lights Out](#easy-lights-out) | What is left to rebuild in a puzzle from 1995? |
| [PathPilot](#pathpilot) | Where does `../../` actually go? |
| [Easy Minesweeper](#easy-minesweeper) | What does a minesweeper with a teacher look like? |

**Tools**

| Open | The question it started from |
| --- | --- |
| [MakeSense](#makesense) | Will this business idea lose money? |
| [Sajilo Quiz](#sajilo-quiz) | How do you run a live quiz with no connection in the hall? |
| [SajiloQR](#sajiloqr) | Can a QR code look like it is from Palpa? |
| [DoTo](#doto) | Can a to-do list understand what you mean? |
| [EasyStack](#easystack) | What is a stack, really? |
| [ProjectShelf](#projectshelf) | Where did I put that repo from March? |
| [Loksewa Tayaari](#loksewa-tayaari) | How do you train for an exam that takes marks away? |

---

## Easy Lights Out

**Q. What is left to rebuild in a puzzle from 1995?**

The board is an apartment block at night. Every light is a window with somebody still awake, tapping one flips its neighbours too, and you are the caretaker. Seven modes, a street of forty houses, and a cat called Batti who gives hints.

![Easy Lights Out home page, a building under the moon](images/lights-out-home.webp)

![The Street, a row of houses to put to bed](images/lights-out-street.webp)

**The hard part.** Some boards can't be solved, and nothing about them looks wrong. Lights Out is secretly algebra where 1 + 1 = 0, so the game solves each board as a set of equations before you see it. An ordinary 5x5 board that has an answer has four of them, so it finds them all and keeps the shortest.

- **My part:** frontend and UI/UX design, on my own project
- **Built with:** Next.js, TypeScript, Zustand, Motion, Web Audio
- **See it:** [play](https://easylightsout.vercel.app) · [the solver](https://easylightsout.vercel.app/solver) · [full working](https://arundada9000.vercel.app/work/easy-lights-out)

---

## PathPilot

**Q. Where does `../../` actually go?**

Type a file path and a paper plane flies it. Get it wrong and the plane lands in the wrong folder, which is how the rest of us learned too, only with broken images. 36 levels, a map everybody shares for a day, and broken links to repair in real code.

![A level, with the typed path drawn as a dashed line over the folders](images/pathpilot-level.webp)

<p>
<img src="images/pathpilot-school.webp" width="70%" alt="Flight School, levels drawn as manila folders in drawers">
<img src="images/pathpilot-phone.webp" width="20%" alt="A level on a phone">
</p>

**The hard part.** Being as strict as a real computer. The first version let you walk through a file as if it was a folder, and its hints once suggested `../undefined`. Now paths follow the Linux and macOS rules, down to `/..` and capital letters, and a test checks that every level can be solved.

- **My part:** frontend and UI/UX design. The first version was built with Sunil Paudyal
- **Built with:** Next.js, TypeScript, plain CSS, Web Audio
- **See it:** [play](https://learn-folder-structure.vercel.app) · [full working](https://arundada9000.vercel.app/work/folder-structure-game)

---

## Easy Minesweeper

**Q. What does a minesweeper with a teacher look like?**

The mines are asleep under a quilt. Wake one, and the game goes back to the moment before your click and tells you whether there was a safe move sitting right there. There usually was.

![Easy Minesweeper home page](images/minesweeper-home.webp)

<p>
<img src="images/minesweeper-board.webp" width="68%" alt="A No Guess board halfway through">
<img src="images/minesweeper-loss.webp" width="24%" alt="The game explaining that the click had an 87% chance of a mine">
</p>

**The hard part.** Being fair. No Guess boards are dealt again and again until the solver can finish one from the first click. It uses only what a player can see, and it never trusts your flags, because a flag is only what you believe.

- **My part:** frontend and UI/UX design, on my own project
- **Built with:** Next.js, TypeScript, Zustand, Motion, Web Audio
- **See it:** [play](https://easyminesweeper.vercel.app) · [full working](https://arundada9000.vercel.app/work/easy-minesweeper)

---

## MakeSense

**Q. Will this business idea lose money?**

Start with a tea shop. Move the price, the cups and the rent, and it tells you which month pays you back. Then do your own idea, with loans, tax and a salary for yourself. There are 18 calculators for smaller questions, and nothing you type leaves your device.

![The front page, a tea shop with sliders for price, cups and rent](images/makesense-landing.webp)

<p>
<img src="images/makesense-dashboard.webp" width="70%" alt="The dashboard, which says it pays you back in month 7">
<img src="images/makesense-phone.webp" width="20%" alt="The same dashboard on a phone">
</p>

**The hard part.** Checking my own sums. While rebuilding it I found that marketing was never taken out of profit, one-time costs were charged every month, and the built-in scenarios changed nothing. It all looked fine, which is the scary part. Now there is one model every screen reads from, decimal arithmetic all the way through, and tests on the sums.

- **My part:** frontend and UI/UX design, on my own project
- **Built with:** Next.js, TypeScript, Zustand, Dexie, decimal.js
- **See it:** [count something](https://makesensebusiness.vercel.app) · [full working](https://arundada9000.vercel.app/work/makesense)

---

## Sajilo Quiz

**Q. How do you run a live quiz with no connection in the hall?**

The whole quiz night runs from one laptop. Teams call a number, you open the card, somebody buzzes, you give the points. After the first visit it never asks for the internet again.

![The question board, thirty number cards on a green cloth](images/quiz-board.webp)

<p>
<img src="images/quiz-buzzers.webp" width="48%" alt="Four buzzers, blue was first">
<img src="images/quiz-cue.webp" width="48%" alt="The host's screen with the answer on it">
</p>

**The hard part.** The hall must see the question and must not see the answer, and there is no server to keep two screens in step. So the projector and the host get a window each, and the windows talk to each other inside the browser. The board owns the truth. The host's screen only asks.

- **My part:** frontend and UI/UX design, on my own project
- **Built with:** React, TypeScript, Vite, hand-written CSS
- **See it:** [open the app](https://sajiloquiz.vercel.app) · [full working](https://arundada9000.vercel.app/work/sajilo-quiz)

---

## SajiloQR

**Q. Can a QR code look like it is from Palpa?**

A QR code and a woven cloth are both a grid of dark and light. So this one is a loom, with patterns from Dhaka cloth. Ten kinds of code, a scanner that shows where a link goes before you open it, and codes that never expire because there is nothing behind them to expire.

![A red and cream QR code hanging on a loom](images/sajiloqr-make.webp)

<p>
<img src="images/sajiloqr-moth.webp" width="70%" alt="The moth test, a QR code with holes that still reads">
<img src="images/sajiloqr-phone.webp" width="20%" alt="Making a code on a phone">
</p>

**The hard part.** Pretty QR codes often don't scan. So every design is read back at three sizes before you download it, and you are told the smallest size to print. The moth test shows the same thing the fun way: moths eat a real code until it gives up.

- **My part:** frontend and UI/UX design, on my own project
- **Built with:** HTML, CSS and JavaScript, uqr, jsQR
- **See it:** [make one](https://sajiloqr.vercel.app) · [full working](https://arundada9000.vercel.app/work/easy-qr-create)

---

## DoTo

**Q. Can a to-do list understand what you mean?**

Type "call mum tomorrow at 6pm" and Dot, who is an orange circle, works out the rest. Tasks, notes, steps and photos in one place, in 18 looks. No account, and no server with a copy.

![DoTo front page, a large orange face with a text field for a mouth](images/doto-dot.webp)

<p>
<img src="images/doto-write.webp" width="31%" alt="Typing a task in plain words">
<img src="images/doto-today.webp" width="31%" alt="Today in the dark">
<img src="images/doto-upcoming.webp" width="31%" alt="Upcoming, with a calendar">
</p>

**The hard part.** Knowing when a word is not a date. The first version saw times in ordinary numbers. Now a word only counts as a date when the words around it say so, and every sentence that fools it becomes a test.

- **My part:** frontend and UI/UX design, on my own project
- **Built with:** Next.js, TypeScript, Dexie, Zustand, Motion
- **See it:** [open the app](https://sajilotodo.vercel.app) · [full working](https://arundada9000.vercel.app/work/doto)

---

## EasyStack

**Q. What is a stack, really?**

It is the ring toy you had as a baby. The last ring on is the first ring off, and that is the whole chapter. Drag the rings, try to steal the bottom one, then watch recursion pile up on the same peg.

![The front page, six painted rings on a peg](images/easystack-home.webp)

<p>
<img src="images/easystack-callstack.webp" width="70%" alt="Fibonacci calls stacked as rings beside the code">
<img src="images/easystack-hanoi.webp" width="20%" alt="Tower of Hanoi on a phone">
</p>

**The hard part.** The call stack viewer used to cheat: it replayed a script I had written by hand. Now it runs the program for real, and you can step backwards through it too.

- **My part:** frontend and UI/UX design, on my own project
- **Built with:** HTML, CSS and JavaScript, no packages at all
- **See it:** [push something](https://easystack.netlify.app) · [full working](https://arundada9000.vercel.app/work/stack-visualizer)

---

## ProjectShelf

**Q. Where did I put that repo from March?**

Twenty folders, three hosts, zero memory. ProjectShelf remembers where every project lives and hands you the exact command to open it again, in your own terminal and editor. Pick five and open them together, if that's the kind of night it is.

![ProjectShelf home page, "Your projects have been everywhere"](images/projectshelf-home.webp)

**The hard part.** A web page is not allowed to start programs, which is good news for everybody except this app. Editors with their own links, like VS Code, open straight away. For terminals and folders it writes the exact command and copies it, so you only paste.

- **My part:** frontend and UI/UX design, on my own project
- **Built with:** Next.js, TypeScript, IndexedDB
- **See it:** [open the shelf](https://sideprojectshelf.vercel.app) · [full working](https://arundada9000.vercel.app/work/project-shelf)

---

## Loksewa Tayaari

**Q. How do you train for an exam that takes marks away?**

Practice for the Computer Operator exam: 345 questions across 17 topics. The mock runs like the real paper, with 50 questions, 45 minutes, +2 for right and -0.4 for wrong. It works offline, for studying on a bus.

![Loksewa Tayaari home page](images/loksewa-tayaari-home.webp)

**The hard part.** Making people meet their mistakes again. Everybody likes practising what they already know. So a question you miss goes into its own deck and keeps coming back, and it only retires after you get it right more than once.

- **My part:** frontend and UI/UX design, on my own project
- **Built with:** HTML, CSS and JavaScript, no libraries
- **See it:** [open the app](https://loksewa-tayaari.vercel.app) · [full working](https://arundada9000.vercel.app/work/loksewa-tayaari)

---

Found a bug, or beat the Street in Easy Lights Out? Tell me: [arunneupane0000@gmail.com](mailto:arunneupane0000@gmail.com). More of my work is in [my notebook](https://arundada9000.vercel.app/work).

<sub>© 2026 Arun Neupane. Screenshots belong to their projects.</sub>
