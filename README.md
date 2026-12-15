# Team 9 Movie Watchlist

<!-- Replace the title with your project name. -->

## What this is

Movie Watchlist is a small web app for our team: you add a movie you want
to watch with its title and genre, and the app shows all movies in a list.

## How to run it

### With Docker Compose

    cp .env.example .env
    docker compose up -d

Put your own password into `.env` first (only letters, digits and `-`). Then open http://localhost:8080. The image is `ecemnazibisler/team-09:stage-2` on Docker Hub. More commands are in [docs/operations.md](docs/operations.md).

### Without Docker

You need Python 3.10 or newer and a running Postgres database. Set `DATABASE_URL` to it first, for example `export DATABASE_URL=postgresql://movies:<password>@localhost:5432/movies`.

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Then open http://127.0.0.1:8000 in your browser. Stop it with `Ctrl+C`.

The entries are kept in a Postgres database. With Docker Compose the database is in a named volume, so the entries are still there after a restart.

## Team

<!-- One row per person: GitHub username and what you mainly take care of.
No real names: this repository is public. -->

| GitHub | Role |
|---|---|
| KevinT67 | Reviews (expert A) |
| Tahasrc | Protecting main, PR template (expert C) |
| EcemNaz21 | Issues and board (expert B) |
## How we work

- Every piece of work starts as an issue on our board "Team 9 Board", under one of our three epics: Entries, Page, Docs.
- For each issue we create a branch from `main`, named after the issue, for example `11-rename-fields`.
- We commit in small steps with messages that say what changed.
- Every change goes into `main` through a pull request. The description follows our template and contains `closes #n`.
- `main` is protected by a ruleset: no direct pushes, every pull request needs one approval from another team member.
- The reviewer comments on at least one line and chooses Approve or Request changes.
- We merge with "Create a merge commit". Every pull request adds one line to `CHANGELOG.md`.

## Sources

- 2026-11-16: Course materials (assessment-1-team-project.md, expert sheets A, B, C), used for the checklist, the ruleset and the PR template
- 2026-11-16: GitHub Docs "Planning and tracking with projects", used for setting up our board
- 2026-11-16: GitHub Docs "Creating rulesets for a repository", used for protecting main
- 2026-11-16: GitHub Docs "Reviewing proposed changes in a pull request", used for reviews

## Use of AI

- 2026-11-16: Claude (Anthropic), used by Ecem for planning our team workflow and the issue texts, checked by comparing the plan with the Assessment 1 checklist
- 2026-11-16: Claude (Anthropic), used by Taha for explaining the assignment, checking our repository against the checklist, helping with the topic and task split, writing issue texts, and step-by-step guidance for issue #7 and PR #8 (PR template), checked by reading the files on GitHub and by Kevin's review
- 2026-11-17: Claude (Anthropic), used by Taha for step-by-step guidance on Git setup, the ruleset push test and PR #18 (#13 page texts), checked by reading the terminal output and git diff
- 2026-11-22: Claude (Anthropic), used by Ecem for step-by-step help with PR #21 and the review of #19, checked by reading the changes on GitHub and by Taha's review of #21
- 2026-11-22: Claude (Anthropic), used by Kevin for reading Ecem's review on #19 and explaining the two fixes (`<tr>` in the table header, `(#11)` in the CHANGELOG), checked by Ecem's review and approval of #19
- 2026-11-22: Claude (Anthropic), used by Kevin for step-by-step help with merging main into the #20 branch on his laptop, resolving the CHANGELOG conflict and fixing Taha's review comments, checked by Taha's review and approval of #20
- 2026-11-22: Claude (Anthropic), used by Kevin for comparing our team plan with the state of the repository and planning the next steps, checked by looking at the PRs and issues on GitHub himself
- 2026-11-22: Claude (Anthropic), used by Taha to install GitHub CLI and to write and post his reviews on PR #20 (Request changes, then Approve after the fix) and PR #21 (Approve) with his permission, checked by Taha reading the comments on GitHub
- 2026-11-23: Claude (Anthropic), used by Kevin for drafting the text of issue #22 (remove button) and explaining why his local files were different from GitHub (wrong branch checked out), checked by comparing the files in VS Code with GitHub after switching to main
- 2026-11-23: Claude (Anthropic), used by Ecem for checking the repository state, planning the remaining steps and the text of issue #23 (sorting), checked by looking at the PRs and issues on GitHub herself
- 2026-11-23: Claude (Anthropic), used by Taha to write the A–Z sorting in app/main.py and to open PR #24 (#23) on his behalf with his permission, checked by a local test of the sort and by Ecem's review
- 2026-11-23: Claude (Anthropic), used by Taha to review Kevin's PR #25 (#22 remove button) and post an Approve with two line comments on his behalf, checked by Taha reading the review on GitHub
- 2026-11-24: Claude (Anthropic), used by Ecem for understanding the sort line in PR #24 and writing the review question, checked by Taha's answer on the PR
- 2026-11-24: Claude (Anthropic), used by Taha to solve the CHANGELOG merge conflict in PR #24 on his laptop (git merge origin/main, kept both lines) with his permission, checked by a local test and GitHub showing the PR as mergeable
- 2026-11-24: Claude (Anthropic), used by Taha for explaining the sort line in PR #24 and helping him write the answer to Ecem's review question, checked by Taha explaining casefold() and sorted() back in his own words
- 2026-11-24: Claude (Anthropic), used by Taha to merge PR #24 after Ecem's approval on his behalf, checked by Taha on GitHub (PR merged, issue #23 closed)
- 2026-11-24: Claude (Anthropic), used by Kevin for suggesting a dark "cinema" design for the page and writing the new style.css and the small changes in index.html (genre tag, 🎬 in the title), checked by running the app locally and looking at the page in the browser
- 2026-11-25: Claude (Anthropic), used by Kevin for the text of issue #26 and step-by-step help with committing, the CHANGELOG line, pushing and opening the pull request, checked by comparing the pull request with our template and the "How we work" rules
- 2026-11-25: Claude (Anthropic), used by Kevin for fixing "uvicorn not found" when starting the app (virtual environment was not activated), checked by starting the app again and opening it in the browser
- 2026-11-25: Claude (Anthropic), used by Kevin for checking our repository against the teachers' interim status list for Assessment 1, checked by looking at the README, pull requests and issues on GitHub ourselves
- 2026-11-25: Claude (Anthropic), used by Taha to review Kevin's PR #27 (#26 dark cinema look) and post an Approve with one line comment on his behalf, checked by Taha reading the review on GitHub
- 2026-11-25: Claude (Anthropic), used by Ecem for checking the repository state against the Assessment 1 checklist, combining the team's AI entries and planning the last steps, checked by looking at the PRs, issues and README on GitHub herself
- 2026-11-16 to 2026-11-25: Claude (Anthropic), used by Taha to check the status of our pull requests, explain the team plan and draft chat messages to the team, checked by Taha comparing it with GitHub
- 2026-12-09: EcemNaz21, Claude, used for step-by-step instructions for .dockerignore, Docker Desktop and pushing the image, checked by comparing with the Assessment 2 sheet
- 2026-12-09: Tahasrc, Claude, used for explaining the Dockerfile line by line and translating my own answers for docs/container.md into English, and for committing and posting my answer to Ecem's review question about EXPOSE and -p, checked by answering the three questions and Ecem's question myself in Turkish first
- 2026-12-09: Tahasrc, Claude, wrote and posted my review of Kevin's PR #38 (Dockerfile) on my behalf: Approve with two line comments and a note about the missing CHANGELOG line, checked by comparing the Dockerfile with the three points from the assignment sheet that I had explained myself for docs/container.md
- 2026-12-09: Tahasrc, Claude, solved the merge conflict in PR #37 on my laptop on my behalf (git merge origin/main, kept Ecem's and my lines in CHANGELOG.md and README.md), checked by GitHub showing the PR as mergeable; I will go through conflict solving with Claude after the assignment
- 2026-12-09: Tahasrc, Claude, put Ecem's image name (ecemnazibisler/team-09:v1) into "How to run it" on my behalf, checked by Ecem's Docker Hub user name, which she sent me herself
- 2026-12-12: Tahasrc, Claude, used for explaining the docker compose commands, translating my own answers for docs/operations.md into English and creating issue #39 on my behalf, checked by answering the five questions myself in Turkish first
- 2026-12-13: Tahasrc, Claude, used for explaining Ecem's two review suggestions and translating my own answers for the new parts of docs/operations.md into English, checked by answering the five questions myself in Turkish first
- 2026-12-14: EcemNaz21, Claude, used for a first version of .env.example and docs/configuration.md and for reviewing PR #41, checked by comparing the variable names with compose.yaml and by explaining the four answers in my own words
- 2026-12-15: Tahasrc, Claude, created the branch 45-depends-on, started Docker Desktop and ran the stack test (up, add an entry, stop db, ps -a, logs app, start db), committed and pushed the change and opened the PR on my behalf, and explained depends_on and restart, checked by writing the two lines in compose.yaml myself and answering the two questions in Turkish first
- 2026-12-15: Tahasrc, Claude, posted my replies to Ecem's two comments on PR #40 on my behalf (13.12), and explained how to solve the merge conflict in PR #40, which I then solved myself in VS Code with "Accept Both Changes", checked by reading the result: no conflict markers left and both Ecem's and my lines kept
- 2026-12-15: Tahasrc, Claude, created issue #49, changed the image name in "How to run it" from v1 to stage-2, then after Ecem's review replaced docker run with the docker compose way and fixed the sentences about Postgres, added the CHANGELOG line, committed, pushed, opened the PR and answered her two comments on my behalf, checked by the stage-2 tag on Ecem's Docker Hub page
- 2026-12-15: Tahasrc, Claude, checked Kevin's PR #51 (docs/architecture.md) against compose.yaml and posted my review on my behalf: Approve with two line comments (depends_on and restart, and a question about the drawing), checked by reading the Turkish summary of architecture.md and agreeing to the review text first
- 2026-12-09: KevinT67, Claude, used to plan stage 2 for our team (seats, order of the PRs, review circle) as a shared work guide, checked by comparing it with the assessment sheet and the updated mail from the lecturer
- 2026-12-09: KevinT67, Claude, used to write the descriptions of the epic Container (#32) and its sub-issues #33, #34, #35, checked by comparing them with the "Done when" column of the sheet
- 2026-12-09: KevinT67, Claude, used to explain the Dockerfile steps and to fix errors while building it (Docker Desktop not running, container name already in use, fresh clone), and it looked at my Dockerfile in VS Code, checked by building the image and opening localhost:8080
- 2026-12-13: KevinT67, Claude, used for a first version of compose.yaml and to explain how to switch to the Postgres storage.py (remove_entry -> delete_entry, psycopg in requirements.txt), checked by docker compose up -d --build, adding and removing a movie, docker compose down and up (entry still there), and stopping and starting db
- 2026-12-13: KevinT67, Claude, used to install Docker on CachyOS and to fix the invalid image name and the missing issue number in PR #41, checked by docker compose ps and by the PR on GitHub
- 2026-12-13: KevinT67, Claude, used to read Ecem's review of PR #41 and to write the descriptions of the epic Stack (#42) and its sub-issues #43, #44, #45, checked by Ecem approving the PR after the changes
- 2026-12-14: KevinT67, Claude, used to check Ecem's PR #46 and to draft my line comment and review, checked by comparing .env.example with compose.yaml and by starting the stack from a fresh clone with cp .env.example .env
- 2026-12-15: KevinT67, Claude, used to check the state of our repository and to plan my remaining tasks, and for a first version of docs/architecture.md, checked by comparing every statement with compose.yaml and rewriting it in my own words
- 2026-12-15: Tahasrc, Claude, solved the merge conflict in PR #50 on my behalf (git merge origin/main, kept Kevin's and my lines in CHANGELOG.md and README.md), checked by GitHub showing the PR as mergeable
