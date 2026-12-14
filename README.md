# Nexus

**Nexus** is a life organizer for developers, built in Python. Its assistant, **Orus**, knows me and keeps every area of my life in one place: work, college, personal projects, job search, social media, lifestyle and investments.

Orus shows what I have to do today, suggests the best time block and the best day for each task, and reminds me on my Mac and iPhone.

**The big rule:** Orus's AI is mine. I build and train my own models first. An LLM may come only at the end, as an option. Nexus is for me first, and ready for other devs later.

> **Current phase:** Phase 1 — Python basics: Nexus in the terminal

**Other files:**

- [`REQUIREMENTS.md`](REQUIREMENTS.md): what Nexus does and the rules it always follows (codes RF, RN and RNF, in Portuguese)
- [`NEXT_STEPS.md`](NEXT_STEPS.md): my current to-do list (in Portuguese)
- [Online plan](https://claude.ai/artifact/WLhh4hrJkYDSV8b747cYR2)

---

## Why I am building Nexus

I am building Nexus to organize every area of my life in one place, so I can be more productive and organized. In Nexus, everything is connected and nothing is split up: work, college, my projects, my job search and the rest of my life live together. Orus, my assistant, helps me make better decisions about my routine. I am also building it to learn Python, SQL, data and AI, from the basics to my own models.

---

## Roadmap

About 31 weeks (7 months), at 6 to 8 hours per week. First I build the organizer and use it every day. Then Orus's AI learns from my data. One rule: finish a phase before starting the next one.

- [x] **Phase 0** — Setup
- [ ] **Phase 1** — Python basics: Nexus in the terminal
- [ ] **Phase 2** — PostgreSQL: model and save everything
- [ ] **Phase 3** — API with FastAPI
- [ ] **Phase 4** — Web app for Mac and iPhone, with reminders
- [ ] **Phase 5** — Planner v1: best block and best day
- [ ] **Phase 6** — Data: weekly review with pandas and charts
- [ ] **Phase 7** — Neural network by hand
- [ ] **Phase 8** — Orus understands my text
- [ ] **Phase 9** — Orus learns me: Planner v2 with AI
- [ ] **Phase 10** — Integrations and next steps

Every phase has a **Goal**, what **I learn**, **Tasks** to tick, and a **Done when** test.

---

## How Nexus works

Every screen talks to one API, and Orus works behind it. Each box shows the phase where I build it.

```mermaid
flowchart TD
    CLI["Terminal<br/>quick commands<br/>(Phase 1)"] --> API
    Web["Web app<br/>Mac and iPhone, reminders<br/>(Phase 4)"] --> API
    Int["Integrations<br/>Calendar, GitHub, Notion<br/>(Phase 10, later)"] -.-> API
    API["Nexus API — FastAPI<br/>the center of everything<br/>(Phase 3)"] --> Orus
    subgraph Orus["Orus — my own AI"]
        Text["Understands text<br/>(Phase 8)"]
        Learn["Learns me<br/>routine and focus<br/>(Phase 9)"]
        Plan["Planner<br/>best block and day<br/>(Phases 5 and 9)"]
        Rem["Reminders<br/>Mac and iPhone<br/>(Phase 4)"]
    end
    Orus --> DB["PostgreSQL<br/>areas, projects, tasks, events, history<br/>(Phase 2)"]
```

I use Nexus in the terminal or in the web app on my Mac and iPhone. Every screen talks to the same API. The API asks Orus what to suggest and when to remind me, and saves everything in PostgreSQL.

---

## Tech decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Database | PostgreSQL on my Mac first, in the cloud from Phase 4 | Free and offline while I learn; in the cloud, my iPhone can reach it |
| Python and the database | Plain SQL with psycopg (an ORM maybe later) | I learn real SQL, which data jobs ask for |
| API | FastAPI | Modern, checks data with Python types, makes interactive docs |
| Mac and iPhone app | An installable React web app (PWA) | One code for both devices, I know React, and it can send notifications |
| Where the API runs | My Mac until Phase 3, a cloud server from Phase 4 | Reminders need the server on 24 hours |
| Many users | A `user_id` in every table from day 1, login with e-mail and password in Phase 4 | Costs almost nothing now and avoids rebuilding the database. Login comes in Phase 4 because the API goes on the internet then |
| Dates | Every date is saved with its time zone (RNF10) | Reminders arrive at the right time |
| AI | My own models first. No LLM or AI API before Phase 10 (RNF13) | I learn machine learning from zero |

---

## Main rules

Nexus always follows these rules, on every screen. The full list is in [`REQUIREMENTS.md`](REQUIREMENTS.md).

- **RN01:** every task has a title and belongs to exactly one area.
- **RN04:** a late task never changes its date by itself. Orus asks me what to do.
- **RN06:** everything I delete goes to the trash for 30 days, then it is deleted forever.
- **RN07:** the planner only suggests. Nothing changes in my schedule without my OK.
- **RN15:** all data has an owner (`user_id`). A user never sees another user's data.

---

## Still open

Questions I still need to answer. Each one has the phase where I need the answer.

- [x] When I mark a task as done, are its subtasks done too? Yes, all of them → RN16
- [x] When a project is finished, what happens to its open tasks? Orus asks for each one: take it out of the project, mark it as done, or cancel it → RN17, RN18
- [x] Reminders that arrive in "do not disturb" mode: are they lost, or do they show up later? One summary when the mode turns off → RN19
- [x] Default routine: max 6h of tasks per day, 15-minute breaks, sleep at 23:00, wake up at 07:00, rest on Sunday → RN20
- [ ] What is special about each area: work, college, job search... (Phase 10)

---

## What I need

Only the cloud server in Phase 4 may cost a little. Everything else is free.

| Tool | What it is for | When |
| --- | --- | --- |
| Python 3.12 or newer | The language of Nexus and Orus | Phase 0 |
| VS Code + Python extension | Where I write the code | Phase 0 |
| Git + GitHub | Save every version of my code | Phase 0 |
| PostgreSQL on my Mac | The database while I learn | Phase 2 |
| psycopg | Python talks to PostgreSQL with plain SQL | Phase 2 |
| python-dotenv | Reads my secrets from `.env` | Phase 2 |
| FastAPI | The API in the middle of everything | Phase 3 |
| pytest | Tests for my API and my business rules | Phase 3 |
| React (PWA) | The web app for Mac and iPhone | Phase 4 |
| Cloud server + cloud PostgreSQL | Keeps Orus on 24 hours for reminders | Phase 4 |
| pandas + matplotlib + Jupyter | Analyze my data and make charts | Phase 6 |
| numpy, scikit-learn, PyTorch | Build and train Orus's models | Phases 7 to 9 |

---

## Project folders

```
nexus/
├── main.py            # starts Nexus in the terminal
├── cli/               # terminal app (Phase 1)
├── db/                # SQL: tables (schema.sql) and changes (Phase 2)
├── api/               # FastAPI back-end (Phase 3)
├── web/               # React web app for Mac and iPhone (Phase 4)
├── orus/              # Orus's AI
│   ├── planner/       # best block and best day (Phases 5 and 9)
│   ├── nn/            # neural network by hand (Phase 7)
│   ├── nlp/           # understands my task text (Phase 8)
│   └── learn/         # learns my routine and focus (Phase 9)
├── notebooks/         # Jupyter: data analysis and ML tests
├── datasets/          # training data
├── models/            # trained models (saved weights)
├── tests/
├── .env               # secrets, like the database password (never on GitHub)
├── .gitignore
├── requirements.txt   # list of libraries
├── CLAUDE.md          # tutor rules for Claude
├── LEARNING.md        # what I learn each week
├── NEXT_STEPS.md      # my current to-do list
├── README.md          # this file
└── REQUIREMENTS.md    # requirements and business rules
```

I create each folder only when its phase starts.

---

## Phase 0 — Setup (done)

**Goal:** my computer is ready, and the project lives on GitHub.

- [x] Install Python, VS Code and Git
- [x] Create the `nexus` repo on GitHub
- [x] Create a virtual environment (`.venv`)
- [x] Create `.gitignore`
- [x] Write `main.py` that prints "Hello, I am Orus"
- [x] First commit and push
- [x] Write the "Why I am building Nexus" part of this README

---

## Phase 1 — Python basics: Nexus in the terminal

**Goal:** in the terminal, I add tasks by area, see my list, mark tasks as done, and see what is due today. My tasks stay saved after I close the program.

**Time:** 3 weeks

**I learn:** variables, strings, `if/else`, loops, lists, dictionaries, functions, dates (`datetime`), files and JSON, `try/except`, modules.

**Tasks**

- [ ] Study variables, strings, `input()` and `print()`
- [ ] Study `if/else` and `while` loops
- [ ] Make the main loop: Orus asks "What do you want to do?" until I type "exit"
- [ ] Study lists and dictionaries. A task is a dictionary: title, area, due date, done
- [ ] Create my list of areas: work, college, personal projects, job search, social media, lifestyle, investments
- [ ] Command "add": add a task with a title and an area. The area must exist (RN01)
- [ ] Command "list": show my tasks grouped by area
- [ ] Command "done": mark a task as done
- [ ] Study functions, then put each command in its own function
- [ ] Save and load my tasks in a JSON file, so they don't disappear
- [ ] Add a due date to tasks (`datetime`) and a command "today": what is due today
- [ ] Optional: a priority for each task (high, medium or low). If I don't choose, it is medium (RN03)
- [ ] Handle wrong input with `try/except`, so Nexus never crashes
- [ ] Move the commands into the `cli/` folder (modules and `import`)

**Done when:** I add, list and finish tasks by area, "today" shows today's tasks, and everything is still there after I close and open Nexus.

---

## Phase 2 — PostgreSQL: model and save everything

**Goal:** all of Nexus's data lives in PostgreSQL on my Mac. Nexus also saves what I do and how long it takes: the data Orus will learn from later.

**Time:** 3 weeks

**I learn:** tables, data modeling (entities, relationships, primary and foreign keys), SQL (`CREATE`, `INSERT`, `SELECT`, `UPDATE`, `DELETE`, `WHERE`, `JOIN`, `GROUP BY`), psycopg, secrets in `.env`.

**Tasks**

- [ ] Install PostgreSQL on my Mac and open it with `psql` or pgAdmin
- [ ] Draw my data model on paper: `users`, `areas`, `projects`, `tasks`, `subtasks`, `tags`, `events`, `activity_log`
- [ ] Put a `user_id` in every table (ready for other devs later)
- [ ] Write the tables in `db/schema.sql` (`CREATE TABLE`) and run it
- [ ] Practice SQL in `psql`: `INSERT`, `SELECT`, `UPDATE`, `DELETE`, `WHERE`
- [ ] Practice `JOIN` (tasks with their area) and `GROUP BY` (tasks per area)
- [ ] Connect Python to PostgreSQL with psycopg. Keep the password in `.env` (`python-dotenv`)
- [ ] Change the terminal app to use the database instead of the JSON file
- [ ] Tasks get a priority (high, medium or low) and an estimated time (RF02, RN03)
- [ ] Edit and delete tasks. Deleted tasks go to the trash for 30 days, and I can bring them back (RF08, RF09, RN06)
- [ ] Areas: create, rename and hide them. An area with tasks can only be hidden, not deleted (RF13, RN12)
- [ ] Add projects: a task can belong to a project of the same area (for example, Farol Pitimbu) (RN02)
- [ ] Projects have a status (active, paused or done), a goal, a final deadline and a color or icon (RF14)
- [ ] When I finish a project with open tasks, Orus asks what to do with each one: take it out of the project, mark it as done, or cancel it (RN17)
- [ ] Task status: open, done or cancelled. Cancelled tasks leave my lists but stay in the history (RN18)
- [ ] Project progress: tasks done ÷ all tasks of the project, without the trash and the cancelled ones (RF15, RN13)
- [ ] Tags and subtasks (a checklist inside a task). When a task is done, all its subtasks are done too (RF05, RF06, RN16)
- [ ] Tasks that repeat: every day, week, month or on chosen days. When I finish one, Nexus creates the next (RF07, RN05)
- [ ] Add fixed events, like classes and meetings, with a start and end time
- [ ] Time tracking: commands "start" and "stop" save how long I worked on a task in `activity_log`
- [ ] Command "week": tasks done this week per area (one SQL query)

**Done when:** Nexus saves everything in PostgreSQL, one SQL query shows my tasks per area, and every start and stop is in the history.

---

## Phase 3 — API with FastAPI

**Goal:** the API becomes the center of Nexus. The terminal app talks to the API, not to the database.

**Time:** 3 weeks

**I learn:** HTTP (methods and status codes), REST, JSON, FastAPI, Pydantic models, organizing code in layers, tests with `pytest`.

**Tasks**

- [ ] Study HTTP: request, response, `GET`, `POST`, `PUT`, `DELETE`, status codes
- [ ] Install FastAPI, make a `/hello` endpoint, and open the interactive docs in the browser
- [ ] Create Pydantic models for task, area, project and event
- [ ] Task endpoints: create, list, update, delete (CRUD)
- [ ] Endpoints for areas, projects and events
- [ ] Endpoint `GET /today`: today's tasks and events
- [ ] Endpoints to start and stop the timer of a task
- [ ] Split the code into layers: routes (API), services (rules), repository (SQL)
- [ ] Change the terminal app to call the API
- [ ] Write tests with `pytest` for my main endpoints

**Done when:** the terminal app works only through the API, and my tests pass.

---

## Phase 4 — Web app for Mac and iPhone, with reminders

**Goal:** Nexus is an app installed on my Mac and iPhone. The "Today" screen shows what to do, I add tasks in seconds, and Orus sends reminders.

**Time:** 5 weeks

**I learn:** React with an API, PWA (manifest and service worker), Web Push notifications, background jobs, login and password hashing, deploying to the cloud.

**Tasks**

- [ ] Create the React app in `web/` and connect it to my API
- [ ] "Today" screen: today's events and tasks, in order
- [ ] Quick add: one text box to add a task in seconds
- [ ] Areas screen: every area with its projects and tasks
- [ ] Week screen: a simple calendar with my events and tasks
- [ ] Make it a PWA: install it on my Mac (Add to Dock) and iPhone (Add to Home Screen)
- [ ] Login with e-mail and password. Passwords are saved as a hash, never as plain text (RF28, RNF01)
- [ ] Reminders in the API: a job that checks every minute if there is something to remind me of
- [ ] Web Push: notifications on my Mac and iPhone
- [ ] 4 types of reminder: morning summary, before a block starts, deadline coming, evening review (RF21–RF24)
- [ ] Late tasks: Orus asks me "do it today, pick a new date, or cancel?" (RF27, RN04)
- [ ] Settings screen: turn each type of reminder on or off and choose how often (RF25)
- [ ] "Do not disturb" mode: no notifications while it is on. When it turns off, one summary shows what I missed (RF26, RN11, RN19)
- [ ] Export all my data as CSV or JSON, and delete my account with all its data (RF29, RF30)
- [ ] Put the API and PostgreSQL in the cloud, with HTTPS, so reminders work 24 hours a day (RNF02, RNF06)
- [ ] Daily database backup, kept for at least 7 days (RNF05)
- [ ] From now on, use Nexus every day: this creates the data Orus learns from

**Done when:** I log in to Nexus installed on my Mac and iPhone, I use the Today screen every day, and a reminder arrives on my iPhone.

---

## Phase 5 — Planner v1: best block and best day

**Goal:** Orus suggests the best time block today and the best day for each task, using rules I write.

**Time:** 3 weeks

**I learn:** algorithms (sorting, scoring, greedy), working with time intervals, designing rules, testing logic.

**Tasks**

- [ ] Context setup: tell Orus my routine (sleep and wake-up time, classes, work hours, max hours of tasks per day, breaks between blocks, rest day) and my goals, and save it in the database. Default routine: max 6h of tasks per day, 15-minute breaks, sleep at 23:00, wake up at 07:00, rest on Sunday (RF17, RN20)
- [ ] Find my free blocks: the day minus fixed events, sleep and rest day (RN08)
- [ ] Give each task a score from its deadline, priority, area and estimated time
- [ ] Greedy algorithm: tasks with the closest deadline and highest priority go first (RN10)
- [ ] Never go over my max hours per day, and always keep the breaks between blocks (RN09)
- [ ] Button "Plan my day": Orus suggests a schedule for today, and I accept, change or refuse it (RF18, RN07)
- [ ] Best day: for a new task, Orus suggests which day of the week has room for it
- [ ] Rules by task type: focus tasks in long blocks, quick tasks in short gaps
- [ ] Save whether I accepted, changed or refused each suggestion. This is data for Phase 9 (RF20)
- [ ] Write tests for the planner with `pytest`

**Done when:** "Plan my day" gives a schedule that respects my events and deadlines, and I use it every morning.

---

## Phase 6 — Data: weekly review with pandas and charts

**Goal:** every Sunday, Nexus shows my week: time per area, tasks done, and how good my time estimates were.

**Time:** 2 weeks

**I learn:** pandas, data cleaning, grouping and metrics, charts with matplotlib, Jupyter, exploring data before modeling.

**Tasks**

- [ ] In a Jupyter notebook, load my data from PostgreSQL with pandas
- [ ] Clean it: missing values, wrong dates, very long timers I forgot to stop
- [ ] Time per area per week
- [ ] Completion rate: tasks done vs tasks planned
- [ ] Estimates vs reality: did tasks take more or less time than I planned?
- [ ] My hours: when in the day I finish the most tasks, by task type
- [ ] Make charts with matplotlib
- [ ] Endpoint `GET /review` and a "Weekly review" screen in the web app
- [ ] Write what I discovered about myself in `LEARNING.md`

**Done when:** the weekly review screen shows my week with charts, and I know which of my hours are best for focus.

---

## Phase 7 — Neural network by hand

**Goal:** I write a small neural network with only Python and numpy, and it learns. This is the base of Orus's AI.

**Time:** 4 weeks

**I learn:** vectors and matrices, dot product, derivatives and the chain rule, gradient descent, loss functions, forward pass, backpropagation, numpy.

**Tasks**

- [ ] numpy basics: arrays, shapes, dot product, broadcasting
- [ ] Math on paper: vectors, matrices, matrix multiplication
- [ ] Math on paper: derivatives, the chain rule, what a gradient is
- [ ] Linear regression by hand: predict how long a task takes from its estimate, with gradient descent (using my own data)
- [ ] One neuron: weights, bias and the sigmoid function
- [ ] Loss functions: mean squared error, then cross-entropy
- [ ] A 2-layer network: the forward pass
- [ ] Backpropagation: compute the gradients, then check them with numbers (gradient check)
- [ ] Train it on XOR (a problem one neuron can't solve)
- [ ] Train it on handwritten digits (MNIST dataset) and get more than 90% accuracy
- [ ] Save and load the weights in `models/`

**Done when:** my numpy network reads handwritten digits with more than 90% accuracy, and I can explain backpropagation on paper.

---

## Phase 8 — Orus understands my text

**Goal:** I type "estudar SQL amanhã 1h" in quick add, and Orus fills in the area, the type, the time and the day by itself. My own model plus simple rules.

**Time:** 4 weeks

**I learn:** NLP basics (tokens, bag of words, TF-IDF), classification, train/test split, accuracy, confusion matrix, regular expressions, PyTorch basics, comparing with scikit-learn.

**Tasks**

- [ ] Export my tasks from PostgreSQL. By now I have months of real tasks: this is my dataset
- [ ] Clean the text: lowercase, no punctuation
- [ ] Write my own bag of words: build a vocabulary, turn each task into a vector
- [ ] Train my Phase 7 network to guess the area from the text (softmax)
- [ ] A second model for the task type (focus, quick, meeting, study...)
- [ ] Measure it: accuracy and confusion matrix. Which areas get mixed up, and why?
- [ ] Rules with regular expressions for days and durations ("amanhã", "sexta", "1h", "30min")
- [ ] Compare with scikit-learn (TF-IDF + Logistic Regression)
- [ ] Rewrite my network in PyTorch: tensors, autograd and the training loop
- [ ] Put the model in the API: quick add fills in the fields, I can fix them, and each fix becomes new training data

**Done when:** quick add guesses the right area for more than 85% of my test tasks, using my own model.

---

## Phase 9 — Orus learns me: Planner v2 with AI

**Goal:** Orus learns how long my tasks really take and my best hours for each type of task. The planner uses this, and Orus starts to suggest things by itself.

**Time:** 4 weeks

**I learn:** regression, features from time data, splitting data by time, error (MAE), baselines, probabilities, retraining models.

**Tasks**

- [ ] Duration model: predict the real time of a task from its estimate, type, area and hour
- [ ] Make a baseline first ("real time = estimate") and measure its error (MAE). My model must beat it
- [ ] Linear regression by hand with numpy, then compare with scikit-learn (a decision tree)
- [ ] Focus model: from my history, the chance I finish each type of task at each hour of the day
- [ ] Planner v2: use both models to fit tasks into my blocks
- [ ] Compare v1 and v2: which plans did I accept more often? (I saved this in Phase 5)
- [ ] Smart suggestions, like "You haven't touched job search in 5 days" or "This usually takes you 2h, not 1h"
- [ ] Retrain the models every week with my new data (a scheduled job)

**Done when:** I accept more plans from Planner v2 than from v1, and Orus sends me useful suggestions by itself.

---

## Phase 10 — Integrations and next steps

I pick these after Phase 9, in any order. Each one teaches something new.

- [ ] Google Calendar: my events come into Nexus by themselves (OAuth and an external API)
- [ ] GitHub: issues from my projects become tasks
- [ ] Notion: import my old notes and tasks, so everything lives in one place
- [ ] Open Nexus to other devs (login comes in Phase 4, and `user_id` is already in every table)
- [ ] Optional LLM: natural chat with Orus, on top of my own models
- [ ] A mini GPT built by me, to understand how LLMs work inside
- [ ] More detail for each area (work, college, job search, social media, lifestyle, investments)

---

## How I work every week

Learn a little, then build a lot. Small steps every week beat one big day.

1. **Monday:** pick 2 or 3 tasks from the current phase.
2. **Study first** (about 40% of the time): one video, article or doc page about the new skill.
3. **Build** (about 60% of the time): write the code myself. Stuck for more than 30 minutes? Ask Claude: it gives hints and explains, but I write all the code.
4. **Commit** to GitHub every day I code, with a short message in English.
5. **Sunday:** tick the boxes in this README, and write 3 lines in `LEARNING.md`: what I learned, what was hard, what is next.
6. **End of each phase:** record a 1-minute demo and post it on LinkedIn. This builds my data/AI portfolio.

Code, comments and commits are in English. It is free English practice.