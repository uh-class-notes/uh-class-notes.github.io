---
layout: default
title: UH Class Notes
---

# UH Class Notes

## Table of contents
* [Overview](#overview)
* [Deployment](#deployment)
* [User Guide](#user-guide)
* [Community Feedback](#community-feedback)
* [Developer Guide](#developer-guide)
* [Development History](#development-history)
* [Continuous Integration](#continuous-integration)
* [Contact Us](#contact-us)
* [Team](#team)

## Overview
The Problem Students at UH Mānoa often have a hard time finding reliable study materials for their specific classes. General note-sharing websites are full of ads, require paid subscriptions, or contain notes that do not match what our local professors actually teach.

The Solution NoteShare Mānoa is a simple, free website built specifically for UH students. Users must register with a valid @hawaii.edu email address. This keeps the site safe and focused on our campus. Students can upload, search, and rate class notes, study guides, and project examples. The site organizes all materials by course number, semester, and professor name so students can find exactly what they need.

### Frameworks and Tools
- [Next.js](https://nextjs.org/) for server-rendered React application routing and implementation.
- [React](https://reactjs.org/) for component-based UI implementation.
- [React Bootstrap](https://react-bootstrap.github.io/) for responsive UI design.
- [TypeScript](https://www.typescriptlang.org/) for type-safe application development.
- [Prisma](https://www.prisma.io/) for database access and data modeling.
- [PostgreSQL](https://www.postgresql.org/) for persistent application data.
- [Playwright](https://playwright.dev/) for end-to-end browser testing.

## Deployment
**Live application:** [Visit NoteShare Mānoa](https://uh-class-notes.vercel.app/)  
**Source code:** [View the GitHub organization and repositories](https://github.com/uh-class-notes)  

The live application is hosted on Vercel, while the GitHub organization contains the project's source code and repositories.

## User Guide
### Home Page
Home Page: A clean page built with Bootstrap 5 that explains what the site does. It features a large button to “Sign in with UH Email”.

![Home Page](images/before-signin-page.png)

### Landing Page
User Profile Page: A page that shows the notes a student has uploaded, the notes they have saved, and the classes they are currently taking.

![Landing Page](images/landing-page.png)

### Note Viewing Page
Note Viewing Page: A page where users can view all posted notes or click a card to read a specific document. A search bar allows users to find specific classes, and sorting options filter notes by semester, professor, or bookmark status.

![Note Viewing Page](images/note-viewing-page.png)

### Read Note Page
Read Note Page: Accessed by clicking a card on the Note Viewing Page. Displays all images in an expanded view along with the title, class, professor, and semester. A bookmark and download button in the upper-right corner allow users to save a specific note.

![Read Note Page](images/read-note-page.png)

### Your Notes Page
Your Notes Page: A similar page to Note Viewing Page that displays all the notes the user has created. Buttons on the side still allow for sorting by class, semester, and professor. The card now has a button that allows for the user to edit their post.

![Your Notes Page](images/your-notes-page.png)

### Sign in and Sign up
Sign in Page: A form that allows users to sign in with their UH email and password.

![Sign-in Page](images/sign-in-page.png)

### Create Note Page
Create Note Page: Displays a form for the posting of a user's notes. In the form, there is a text input for the title, name of the class, name of the professor, and a description of the notes. A dropdown is used for selecting a semester. A section for uploading images is at the bottom.

![Create Note Page](images/create-note-page.png)
![Create Note Page Details](images/create-note-page2.png)

### Edit Note Page
Edit Note Page: Similar to Create Note Page. Displays the details of the current post and allows for the original user to edit aspects of it. At the bottom there is a cancel or confirm button that saves the changes.

![Edit Note Page](images/edit-note-page.png)
![Edit Note Page Details](images/edit-note-page2.png)

### Group Page
Group Page: Shows all the groups the user is included in. Clicking on a group takes the user to a page that shows the notes posted in that group.

![Group Page](images/group-page.png)
![Group Page](images/group-viewing-page.png)

### Account Page
Account Page: Displays the user's email, average rating for all posts, and number of posts. Underneath, a leaderboard shows all users on the website.

![Account Page](images/account-page.png)

## Community Feedback

### Suggestions and Solutions from Development Milestones
During development, users suggested improvements in reporting, contribution incentives, class organization, and note privacy. The team proposed the following solutions:

- **Reporting inappropriate notes:** Allow users to report notes and give administrators the ability to delete reported content.
- **Encouraging note contributions:** Add a mystery prize connected to the leaderboard as an incentive for users to contribute notes.
- **Saving and organizing classes:** Let users save classes or upload a class schedule so the application can automatically identify their enrolled classes.
- **Privacy and group sharing:** Allow users to keep notes private and share them with selected members of a group.

### Community Testing Feedback
- **Testing method:** [Testing involved at least five UH community members outside ICS 314. They opened the nearly finished website and tested out the features with limited guidance. Raw opinions were voiced during testing and questions about functionality were asked.] 
- **What worked well:** [The social media aspect seemed very apparent, and would likely be used for more than class notes. The idea behind the website seemed useful as study material is sometimes not provided by teachers.] 
- **Issues and suggestions:** [The groups page didn't seem to have all the functionality expected, such as notes specifically for groups. The UX felt lacking is some areas such as clearing the search function and the dropdown menus feeling restrictive.] 
- **Our response:** [Major issues with the web pages were addressed and improved based on the feedback. More vague improvements were dealt with on a case by case basis as some people expected different things out the website. What we ended up going with felt like a good balance between all the testers.] 

## Developer Guide
The application source code is in the [UH Class Notes repository](https://github.com/uh-class-notes/uh-class-notes). It is a Next.js application that uses PostgreSQL and Prisma.

### Local installation

Prerequisites: install [Node.js LTS](https://nodejs.org/) and [PostgreSQL](https://www.postgresql.org/download/).

1. Clone the application repository and install its dependencies:

   ```sh
   git clone https://github.com/uh-class-notes/uh-class-notes.git
   cd uh-class-notes
   npm install
   ```

2. Create a local PostgreSQL database, for example `uh_class_notes`.
3. Copy `sample.env` to `.env`. Set `DATABASE_URL` to the connection string for your local database, and set `AUTH_SECRET` to a unique secret. For local development, set `AUTH_URL` to `http://localhost:3000`.
4. To test email verification, configure `GMAIL_USER` and `GMAIL_APP_PASSWORD` with a dedicated Gmail account and its Google App Password. Keep `.env` and all credentials private; never commit them.
5. Apply the database migrations and generate the Prisma client:

   ```sh
   npx prisma migrate dev
   npx prisma generate
   ```

6. Start the development server and open [http://localhost:3000](http://localhost:3000):

   ```sh
   npm run dev
   ```

### Application Design

The application uses the Next.js App Router with server components and server actions for page rendering and database operations. React and React Bootstrap provide reusable components and responsive interfaces. NextAuth credentials authentication restricts protected features to signed-in users and supports `USER` and `ADMIN` roles.

The primary application areas are:

- Notes: browse, create, edit, download, bookmark, vote on, and report notes.
- Classes: import UH course offerings, save classes, and associate notes with classes and semesters.
- Groups: create study groups, invite users, accept or decline invitations, and view shared group notes.
- Account: view leaderboard information, note activity, credits, and redeemable rewards.
- Administration: review reported notes and manage site content and accounts.

Prisma is used to access PostgreSQL, and protected server actions verify the current session before allowing users to change or delete resources.

### Data Model

The database is organized around users, notes, UH class information, groups, and community interactions:

- **User**: stores the user's email, password, role, email-verification status, and reward credits. A user may own or create notes, saved classes, saved note classes, bookmarks, votes, reports, and group memberships.
- **NoteData**: represents an uploaded note and includes its title, semester, subject, course number, section, instructor, date, visibility, file content or URL, and text content. Notes belong to a user and may receive votes, bookmarks, reports, and vote credits.
- **Course, Term, Offering, and OfferingMeeting**: represent UH class catalog data imported from the UH course availability API. Courses have subject and course numbers, terms identify semesters and years, offerings identify sections and instructors, and meetings contain meeting times and locations.
- **SavedClass**: connects a user to a specific UH offering when the user saves a class.
- **SavedNoteClass**: records a user's selected course and section when organizing notes independently of the imported offering catalog.
- **StudyGroup, StudyGroupMember, and StudyGroupInvite**: support group ownership, membership, roles, invitations, and invitation status.
- **NoteVote and VoteCredit**: track leaderboard and credit activity so that a user's vote contributions and note popularity can be calculated without allowing duplicate voting records.
- **NoteBookmark and NoteReport**: support saving notes for later and allowing community members to report inappropriate notes.
- **RewardRedemption**: records rewards redeemed with account credits.

UH class and offering data is loaded through the `import:classes` command. Development accounts and UH class data are loaded through `npm run seed`.

### Initialization

The database schema is applied by the migration commands above. To load the development accounts and UH class data, run `npm run seed` against your local development database. The `npm run import:classes` command imports UH class offerings and meeting schedules; both commands default to term `202710` and campus `MAN`. Set `UH_TERM` or `UH_CAMPUS` before running an import to choose a different term or campus. Do not run development seed data against the production database.

### Quality assurance

- Run ESLint with `npm run lint`.
- Create a production build with `npm run build`.
- Run the end-to-end Playwright tests with `npx playwright install` (first time only), followed by `npm run playwright`. The test command starts the production server, so build the application first. The local database must be migrated and the test environment variables must be configured.
- Run `npm run format:check` to check formatting.

GitHub Actions runs the migrations, lint, production build, and Playwright tests on pushes and pull requests to `main` or `master`. See the [CI workflow](https://github.com/uh-class-notes/uh-class-notes/blob/main/.github/workflows/ci.yml).

### Deployment

The production application is hosted on [Vercel](https://uh-class-notes.vercel.app/). To deploy, connect the `uh-class-notes/uh-class-notes` GitHub repository to a Vercel project and deploy the `main` branch. In the Vercel project settings, configure `DATABASE_URL` for the production PostgreSQL database, a secure `AUTH_SECRET`, `AUTH_URL` set to the public application URL, and the dedicated Gmail credentials `GMAIL_USER` and `GMAIL_APP_PASSWORD`. Do not use the example values from `sample.env` in production.

Before deploying database schema changes, run `npx prisma migrate deploy` with `DATABASE_URL` set to the production database. Then deploy the application and verify it is available at the production URL. Keep production credentials in Vercel's environment-variable settings, not in the repository.

## Continuous Integration
[![CI](https://github.com/uh-class-notes/uh-class-notes/actions/workflows/ci.yml/badge.svg)](https://github.com/uh-class-notes/uh-class-notes/actions/workflows/ci.yml)
The GitHub Actions CI pipeline runs on pushes and pull requests to `main`. It provisions PostgreSQL, installs dependencies and Playwright browsers, generates the Prisma client, deploys migrations, runs ESLint and the Next.js build, and executes Playwright end-to-end tests.

- [View the CI workflow definition](https://github.com/uh-class-notes/uh-class-notes/blob/main/.github/workflows/ci.yml)

## Development History

The UH Class Notes team used [Issue Driven Project Management (IDPM)](https://courses.ics.hawaii.edu/ics314f26/morea/project-management/reading-guidelines-idpm.html) to plan releases and track development:

- Work was organized into the M1, M2, and M3 milestones.
- Each milestone's tasks were recorded as GitHub issues and tracked on its project board.
- Issues described the work and included checklists; assigned issues identified a developer responsible for the task.
- Issue descriptions specified `issue-<number>` branches; an M2 follow-up remains to audit branch naming.
- The project boards tracked task status, and completed issues were closed.
- Effort tracking was part of milestone reporting; the M2 board still has an open effort-tracking follow-up.

The sections below summarize completed work and remaining work for each milestone.

### Milestone 1: Initial Application Release
- **Goal:** Deliver the first release with a clear Vercel landing page and login option, plus mockups for at least four additional pages.
- **Completed work:**
  - Deployed the landing page to Vercel with an explanation of the application and a login option.
  - Created mockups for at least four additional pages, including note cards and an individual note view.
- **Project Board:** [View M1 completed issues](https://github.com/orgs/uh-class-notes/projects/1/views/1)

![Project Board 1](images/project-board-1.png)

### Milestone 2: Expanded Database-Backed Application
- **Goal:** Deliver at least four functional pages beyond the landing page, with database read/write functionality, automated tests, and continuous integration.
- **Completed work:**
  - Implemented database-backed note creation and display.
  - Added class search and sorting, private posts, and the account leaderboard.
  - Integrated API data retrieval for UH class offerings and related application data.
  - Created a group-page mockup.
  - Added Playwright availability tests for selected pages and forms, GitHub Actions CI, and a CI status badge.
- **Follow-up:**
  - Implement the remaining group-page functionality.
  - Add Playwright tests for the remaining list pages.
- **Project Board:** [View M2 issues](https://github.com/orgs/uh-class-notes/projects/2/views/1)

![Project Board 2](images/project-board-2.png)

### Milestone 3: Final Release and Community Validation
- **Goal:** Expand the application with real UH data and new class, account, moderation, and leaderboard features, then validate it through acceptance testing and community feedback.
- **Completed work:**
  - Finished the group functionality that had been mockup-only in M2.
  - Updated note records to store dates and added date-and-time sorting for notes.
- **In progress:**
  - Add class saving and semester schedules.
  - Restrict registration to `@hawaii.edu` addresses.
  - Add post moderation and reporting, and refine the leaderboard.
- **Follow-up:**
  - Add substantial real UH course data and student-contributed materials.
  - Complete acceptance testing and finish the M3 board tasks.
- **Project Board:** [View M3 issues](https://github.com/orgs/uh-class-notes/projects/4/views/1)

![Project Board 3](images/project-board-3.png)

## Contact Us
For questions, suggestions, or issues with NoteShare Mānoa, email us at [uhclassnotes@proton.me](mailto:uhclassnotes@proton.me).

## Team
- [Kenneth Chun](https://github.com/Kenneth-Chun)
- [Caden Sato](https://github.com/CSato8)
- [Walker Sun](https://github.com/wsun6)

### Team Documentation
- [Team Collaboration Agreement](https://docs.google.com/document/d/1-0eQiXwZ9dPu8a4zg0SXt7MwM6YCHCtMapUfO-PRrIM/edit?usp=sharing) *(Public view-only link)*
