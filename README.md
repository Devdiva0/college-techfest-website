# 🎉 College TechFest Website

<p align="center">
  <strong>One platform. Every event. One unforgettable tech fest.</strong><br>
  A team-built website to showcase the college tech fest, publish event details, manage registrations, and keep participants updated.
</p>

<p align="center">
  <img alt="Project status" src="https://img.shields.io/badge/status-in%20development-orange">
  <img alt="Project type" src="https://img.shields.io/badge/project-team%20project-blue">
  <img alt="Contributions" src="https://img.shields.io/badge/contributions-welcome-brightgreen">
</p>

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Objectives](#-objectives)
- [Scope and Features](#-scope-and-features)
- [User Roles](#-user-roles)
- [Recommended Technology Stack](#-recommended-technology-stack)
- [Project Activities and Work Plan](#-project-activities-and-work-plan)
- [Proposed Website Pages](#-proposed-website-pages)
- [System Architecture](#-system-architecture)
- [Repository Structure](#-repository-structure)
- [Database Design](#-database-design)
- [API Plan](#-api-plan)
- [Development Workflow](#-development-workflow)
- [Testing Plan](#-testing-plan)
- [Deployment Checklist](#-deployment-checklist)
- [Team Responsibilities](#-team-responsibilities)
- [How to Run Locally](#-how-to-run-locally)
- [Git and Contribution Guidelines](#-git-and-contribution-guidelines)
- [Future Enhancements](#-future-enhancements)

---

## 🌟 Project Overview

**College TechFest Website** is a centralized web platform for the planning, promotion, and management of a college-level technical festival. It gives students a single place to explore events, view schedules, learn about speakers and sponsors, register for competitions, and receive important announcements.

The website will also provide an administrative area through which authorized organizers can manage event information, registrations, schedules, announcements, and other fest content.

> **Project status:** Planning / development  
> **Repository:** `college-techfest-website`  
> **Project type:** Collaborative college team project

This README describes the proposed scope, activities, architecture, folder structure, and database design. The team can update the stack, schema, and modules as implementation decisions are finalized.

## 🎯 Objectives

- Create an attractive, responsive, and easy-to-use fest website.
- Present all technical events, workshops, competitions, and schedules clearly.
- Allow participants to register online and review their registration details.
- Give organizers a secure way to manage website content and registrations.
- Share announcements and important updates from one central location.
- Reduce manual coordination and make event information easier to access.
- Build the project using collaborative software-development practices.

## ✨ Scope and Features

### Participant-facing features

| Module | Planned functionality |
|---|---|
| Home page | Fest introduction, theme, dates, highlights, and calls to action |
| About | Fest overview, objectives, organizing committee, and college details |
| Events | Event catalogue with categories, descriptions, rules, dates, and venues |
| Event details | Eligibility, team size, prizes, instructions, and registration link |
| Registration | Participant details, team details, and event selection |
| Schedule | Day-wise event timeline and venue information |
| Speakers / Guests | Guest profiles, sessions, and talk details |
| Sponsors | Sponsor logos, names, and website links |
| Announcements | Notices, deadlines, schedule changes, and important updates |
| Gallery | Photos and videos from previous or current fest activities |
| Contact | Help desk details and contact form |
| Authentication | Sign-up, login, logout, and participant profile (if required) |

### Organizer / admin features

- Secure admin login and role-based access.
- Create, edit, publish, unpublish, and delete event listings.
- View, search, filter, and export registrations.
- Manage event schedules, venues, and event capacity.
- Publish and update announcements.
- Manage sponsor, speaker, and gallery information.
- View a dashboard with basic counts and activity summaries.

### MVP (first release)

The first working release should prioritize:

1. Home, About, Events, Event Details, Schedule, and Contact pages.
2. Event registration with input validation.
3. Database storage for events and registrations.
4. Admin access to manage events and view registrations.
5. Responsive layout and basic accessibility.
6. Deployment with working navigation and error handling.

Features such as online payments, QR check-in, certificates, and live results can be considered later.

## 👥 User Roles

| Role | Permissions |
|---|---|
| Visitor | Browse public pages, events, schedules, sponsors, and announcements |
| Participant | Register for events and view their own registration details |
| Event Coordinator | View/manage registrations and information for assigned events |
| Admin | Manage users, events, registrations, schedules, announcements, and site content |

The backend must verify permissions. Hiding an admin button in the frontend is not sufficient security.

## 🧰 Recommended Technology Stack

The following is a suggested stack, not a requirement. Replace it with the technologies selected by the team.

| Layer | Suggested technology | Purpose |
|---|---|---|
| Frontend | React + Vite | Component-based user interface |
| Styling | Tailwind CSS or CSS Modules | Responsive styling and reusable design |
| Routing | React Router | Navigation between pages |
| Backend | Node.js + Express.js | REST API and application logic |
| Database | PostgreSQL | Persistent relational data |
| ORM / database access | Prisma or `pg` | Database queries and migrations |
| Authentication | Secure sessions or JWT | Login and access control |
| Validation | Zod / Joi / express-validator | Validate incoming data |
| Image storage | Cloudinary or object storage | Event, sponsor, and gallery images |
| Version control | Git + GitHub | Team collaboration and code review |
| Deployment | Vercel (frontend) + Render / Railway (API and database) | Hosting |

## 🗓️ Project Activities and Work Plan

Use this as the project checklist. Assign an owner and target date to every task in the team's project board.

### Phase 1 — Planning and requirement analysis

- [ ] Confirm the fest name, theme, dates, venue, and target audience.
- [ ] Meet organizers and collect website requirements.
- [ ] Identify participant, coordinator, and admin workflows.
- [ ] Finalize MVP features and separate future enhancements.
- [ ] Prepare use cases and user stories.
- [ ] Identify content required: event descriptions, rules, images, sponsors, and contacts.
- [ ] Define project milestones, responsibilities, and communication channels.
- [ ] Record assumptions, dependencies, and risks.

**Deliverables:** Requirement document, feature list, user stories, initial project timeline.

### Phase 2 — UI/UX design

- [ ] Research relevant college fest and event websites.
- [ ] Define the visual direction, theme, colors, typography, and design system.
- [ ] Create a sitemap and navigation structure.
- [ ] Prepare low-fidelity wireframes.
- [ ] Design high-fidelity desktop and mobile screens.
- [ ] Design reusable components: navbar, footer, buttons, cards, forms, and modals.
- [ ] Create participant registration and admin dashboard flows.
- [ ] Review designs with teammates and organizers.
- [ ] Check contrast, keyboard navigation, labels, and responsive behavior.

**Deliverables:** Sitemap, wireframes, UI design, component styles, approved user flows.

### Phase 3 — Repository and development setup

- [ ] Create the GitHub repository and add collaborators.
- [ ] Agree on the branch and pull-request strategy.
- [ ] Set up frontend and backend projects.
- [ ] Configure environment variables and `.gitignore`.
- [ ] Add code formatting and linting.
- [ ] Configure the database and initial migration workflow.
- [ ] Add a basic health-check API route.
- [ ] Create development, staging, and production configuration.

**Deliverables:** Running starter application, repository conventions, database connection.

### Phase 4 — Frontend development

- [ ] Build the global layout, navbar, footer, and responsive navigation.
- [ ] Implement the home page and fest introduction.
- [ ] Implement About, Events, Event Details, and Schedule pages.
- [ ] Build reusable event cards, category filters, and search.
- [ ] Implement registration and contact forms.
- [ ] Build announcements, sponsors, speakers, and gallery sections.
- [ ] Add loading, empty, success, and error states.
- [ ] Connect pages to backend APIs.
- [ ] Test layouts on mobile, tablet, and desktop.

**Deliverables:** Responsive participant-facing website connected to APIs.

### Phase 5 — Backend and database development

- [ ] Design and review the database schema.
- [ ] Create tables, constraints, indexes, and migrations.
- [ ] Implement authentication and password hashing if accounts are included.
- [ ] Implement role-based authorization.
- [ ] Build event CRUD APIs.
- [ ] Build registration and participant APIs.
- [ ] Build schedule, venue, announcement, sponsor, and gallery APIs.
- [ ] Add server-side validation and consistent error responses.
- [ ] Prevent duplicate registrations where applicable.
- [ ] Add pagination, filtering, and search for admin lists.
- [ ] Add logging and safe handling of secrets.

**Deliverables:** Documented API, working database, tested backend modules.

### Phase 6 — Admin dashboard

- [ ] Create protected admin and coordinator routes.
- [ ] Build dashboard summary cards.
- [ ] Add event management screens.
- [ ] Add registration search, filters, and export.
- [ ] Add schedule and venue management.
- [ ] Add announcement and content management.
- [ ] Restrict coordinator access to assigned events if that workflow is required.

**Deliverables:** Functional admin dashboard with permission checks.

### Phase 7 — Integration and quality assurance

- [ ] Connect all frontend forms and views to the backend.
- [ ] Test successful and unsuccessful registration flows.
- [ ] Test invalid input, duplicate registration, and capacity limits.
- [ ] Test authentication, authorization, and session expiry.
- [ ] Test all navigation links and page routes.
- [ ] Test responsive behavior and major browsers.
- [ ] Check accessibility, performance, and image optimization.
- [ ] Fix bugs and retest affected features.
- [ ] Review the application with organizers and collect feedback.

**Deliverables:** Tested release candidate and bug-fix list.

### Phase 8 — Deployment and launch

- [ ] Configure production environment variables.
- [ ] Deploy the frontend, backend, and database.
- [ ] Configure production database migrations and backups.
- [ ] Configure the frontend API base URL and CORS policy.
- [ ] Add the production domain and HTTPS.
- [ ] Test the live site on mobile and desktop.
- [ ] Verify registration, admin access, and email/notification workflows if used.
- [ ] Prepare a rollback plan and monitor errors after launch.
- [ ] Publish the website and share it with participants.

**Deliverables:** Live website, deployment notes, launch checklist.

### Suggested milestone plan

| Milestone | Target window | Outcome |
|---|---|---|
| M1: Requirements approved | Week 1 | Scope and user stories finalized |
| M2: UI/UX approved | Week 2 | Sitemap and screens ready |
| M3: Core setup complete | Week 3 | Frontend, backend, and database running |
| M4: Core features complete | Weeks 4–5 | Events and registration working |
| M5: Admin and integration | Week 6 | Management workflows connected |
| M6: Testing and launch | Week 7 | Production-ready release |

Adjust the timeline to match the fest date, team size, and academic deadlines.

## 🧭 Proposed Website Pages

| Page / route | Purpose | Access |
|---|---|---|
| `/` | Landing page and fest highlights | Public |
| `/about` | About the fest and organizers | Public |
| `/events` | Browse and filter events | Public |
| `/events/:slug` | Event details and registration action | Public |
| `/schedule` | Day-wise schedule | Public |
| `/speakers` | Guest and speaker profiles | Public |
| `/sponsors` | Sponsor information | Public |
| `/announcements` | Latest notices | Public |
| `/gallery` | Fest photos and videos | Public |
| `/contact` | Contact and help form | Public |
| `/login` | Participant/admin login, if accounts are used | Public |
| `/register` | Participant account creation, if required | Public |
| `/dashboard` | Participant's registrations | Participant |
| `/admin` | Admin overview | Admin |
| `/admin/events` | Manage events | Admin / authorized coordinator |
| `/admin/registrations` | Manage registrations | Admin / authorized coordinator |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Visitor / Participant / Admin] --> B[React Frontend]
    B --> C[Express REST API]
    C --> D[Authentication and Authorization]
    C --> E[Application Services]
    E --> F[(PostgreSQL Database)]
    E --> G[Image / File Storage]
    E --> H[Email or Notification Service]
```

**Request flow:**

1. A user opens a page in the frontend.
2. The frontend requests event, schedule, or other data from the backend API.
3. The backend validates the request and checks permissions where needed.
4. Application services read or update database records.
5. The API returns a structured response.
6. The frontend displays the result and provides feedback to the user.

## 📁 Repository Structure

Suggested structure for a React + Express + PostgreSQL implementation:

```text
college-techfest-website/
│
├── client/                         # React frontend
│   ├── public/
│   │   ├── images/
│   │   ├── icons/
│   │   └── favicon.ico
│   │
│   ├── src/
│   │   ├── assets/                 # Images, fonts, static assets
│   │   ├── components/             # Shared UI components
│   │   │   ├── common/
│   │   │   ├── layout/
│   │   │   └── events/
│   │   ├── pages/                  # Route-level pages
│   │   │   ├── Home/
│   │   │   ├── About/
│   │   │   ├── Events/
│   │   │   ├── EventDetails/
│   │   │   ├── Schedule/
│   │   │   ├── Contact/
│   │   │   ├── Login/
│   │   │   └── Admin/
│   │   ├── hooks/                  # Custom React hooks
│   │   ├── services/               # API client and service functions
│   │   ├── context/                # Shared application state
│   │   ├── routes/                 # Route definitions and guards
│   │   ├── utils/                  # Helper functions
│   │   ├── styles/                 # Global styles and design tokens
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── .env.example
│   └── package.json
│
├── server/                         # Node.js + Express backend
│   ├── src/
│   │   ├── config/                 # Database and app configuration
│   │   ├── controllers/            # Request handlers
│   │   ├── services/               # Business logic
│   │   ├── models/                 # Data models / ORM definitions
│   │   ├── routes/                 # API route definitions
│   │   ├── middleware/             # Auth, validation, error handling
│   │   ├── validators/              # Request validation schemas
│   │   ├── utils/                  # Shared backend helpers
│   │   ├── app.js
│   │   └── server.js
│   ├── prisma/                     # If Prisma is selected
│   │   ├── schema.prisma
│   │   └── migrations/
│   ├── tests/
│   ├── .env.example
│   └── package.json
│
├── docs/                           # Project documentation
│   ├── requirements.md
│   ├── user-stories.md
│   ├── wireframes-and-design.md
│   ├── database-schema.md
│   ├── api-documentation.md
│   └── meeting-notes/
│
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── pull_request_template.md
│
├── .gitignore
├── LICENSE
└── README.md
```

Keep frontend and backend responsibilities separate. If the team chooses a different stack, preserve the same logical separation while adapting filenames and conventions.

## 🗄️ Database Design

### Overview

The proposed relational database is **PostgreSQL**. It separates users, events, registrations, venues, schedules, sponsors, and announcements to reduce duplicated data and make reporting easier.

### Entity relationship diagram

```mermaid
erDiagram
    USERS ||--o{ REGISTRATIONS : submits
    EVENTS ||--o{ REGISTRATIONS : receives
    CATEGORIES ||--o{ EVENTS : groups
    VENUES ||--o{ SCHEDULES : hosts
    EVENTS ||--o{ SCHEDULES : appears_in
    USERS ||--o{ EVENT_COORDINATORS : assigned
    EVENTS ||--o{ EVENT_COORDINATORS : managed_by
    SPONSORS ||--o{ EVENT_SPONSORS : supports
    EVENTS ||--o{ EVENT_SPONSORS : sponsored_for

    USERS {
        bigint id PK
        varchar full_name
        varchar email UK
        varchar password_hash
        varchar role
        timestamp created_at
    }
    CATEGORIES {
        bigint id PK
        varchar name UK
        text description
    }
    EVENTS {
        bigint id PK
        bigint category_id FK
        varchar title
        varchar slug UK
        text description
        varchar status
        int capacity
        timestamp registration_deadline
    }
    REGISTRATIONS {
        bigint id PK
        bigint user_id FK
        bigint event_id FK
        varchar registration_code UK
        varchar status
        timestamp registered_at
    }
    VENUES {
        bigint id PK
        varchar name
        text location_details
        int capacity
    }
    SCHEDULES {
        bigint id PK
        bigint event_id FK
        bigint venue_id FK
        timestamp starts_at
        timestamp ends_at
    }
    EVENT_COORDINATORS {
        bigint user_id FK
        bigint event_id FK
    }
    SPONSORS {
        bigint id PK
        varchar name
        varchar website_url
        varchar logo_url
    }
    EVENT_SPONSORS {
        bigint event_id FK
        bigint sponsor_id FK
    }
```

### Table descriptions

| Table | Purpose |
|---|---|
| `users` | Stores participant, coordinator, and admin accounts |
| `categories` | Groups events, such as coding, robotics, design, or gaming |
| `events` | Stores event descriptions, rules, capacity, status, and deadlines |
| `registrations` | Connects participants to events and tracks registration status |
| `venues` | Stores event locations and venue capacity |
| `schedules` | Stores event timings and assigned venues |
| `event_coordinators` | Maps coordinators to the events they manage |
| `sponsors` | Stores sponsor details and logo links |
| `event_sponsors` | Maps sponsors to the events they support |
| `announcements` | Stores notices published by organizers |
| `gallery_items` | Stores image/video metadata and captions |
| `contact_messages` | Stores messages submitted through the contact form |

### Core SQL schema

The following is a starting schema. Add or change columns as the requirements become clearer. Run it through version-controlled migrations rather than manually changing production tables.

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name VARCHAR(120) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    role VARCHAR(20) NOT NULL DEFAULT 'participant'
        CHECK (role IN ('participant', 'coordinator', 'admin')),
    phone VARCHAR(20),
    college_name VARCHAR(180),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE categories (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE,
    description TEXT
);

CREATE TABLE events (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    category_id BIGINT REFERENCES categories(id) ON DELETE SET NULL,
    title VARCHAR(180) NOT NULL,
    slug VARCHAR(200) NOT NULL UNIQUE,
    description TEXT NOT NULL,
    rules TEXT,
    event_type VARCHAR(20) NOT NULL DEFAULT 'individual'
        CHECK (event_type IN ('individual', 'team')),
    min_team_size INT NOT NULL DEFAULT 1 CHECK (min_team_size >= 1),
    max_team_size INT NOT NULL DEFAULT 1 CHECK (max_team_size >= min_team_size),
    capacity INT CHECK (capacity IS NULL OR capacity >= 0),
    registration_deadline TIMESTAMPTZ,
    status VARCHAR(20) NOT NULL DEFAULT 'draft'
        CHECK (status IN ('draft', 'published', 'closed', 'completed')),
    banner_url TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE registrations (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    event_id BIGINT NOT NULL REFERENCES events(id) ON DELETE CASCADE,
    registration_code VARCHAR(40) NOT NULL UNIQUE,
    team_name VARCHAR(120),
    team_members JSONB NOT NULL DEFAULT '[]'::jsonb,
    status VARCHAR(20) NOT NULL DEFAULT 'confirmed'
        CHECK (status IN ('pending', 'confirmed', 'cancelled', 'waitlisted')),
    registered_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (user_id, event_id)
);

CREATE TABLE venues (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    location_details TEXT,
    capacity INT CHECK (capacity IS NULL OR capacity >= 0)
);

CREATE TABLE schedules (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    event_id BIGINT NOT NULL REFERENCES events(id) ON DELETE CASCADE,
    venue_id BIGINT REFERENCES venues(id) ON DELETE SET NULL,
    starts_at TIMESTAMPTZ NOT NULL,
    ends_at TIMESTAMPTZ NOT NULL,
    notes TEXT,
    CHECK (ends_at > starts_at)
);

CREATE TABLE event_coordinators (
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    event_id BIGINT NOT NULL REFERENCES events(id) ON DELETE CASCADE,
    PRIMARY KEY (user_id, event_id)
);

CREATE TABLE sponsors (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(160) NOT NULL,
    tier VARCHAR(60),
    website_url TEXT,
    logo_url TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE event_sponsors (
    event_id BIGINT NOT NULL REFERENCES events(id) ON DELETE CASCADE,
    sponsor_id BIGINT NOT NULL REFERENCES sponsors(id) ON DELETE CASCADE,
    PRIMARY KEY (event_id, sponsor_id)
);

CREATE TABLE announcements (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(180) NOT NULL,
    body TEXT NOT NULL,
    published BOOLEAN NOT NULL DEFAULT FALSE,
    published_at TIMESTAMPTZ,
    created_by BIGINT REFERENCES users(id) ON DELETE SET NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE gallery_items (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(180),
    media_url TEXT NOT NULL,
    media_type VARCHAR(10) NOT NULL
        CHECK (media_type IN ('image', 'video')),
    caption TEXT,
    published BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE contact_messages (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(120) NOT NULL,
    email VARCHAR(255) NOT NULL,
    subject VARCHAR(180),
    message TEXT NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'new'
        CHECK (status IN ('new', 'in_progress', 'resolved')),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_events_category ON events(category_id);
CREATE INDEX idx_events_status ON events(status);
CREATE INDEX idx_registrations_event ON registrations(event_id);
CREATE INDEX idx_registrations_user ON registrations(user_id);
CREATE INDEX idx_schedules_start ON schedules(starts_at);
CREATE INDEX idx_announcements_published ON announcements(published, published_at);
```

**Important design notes**

- The `UNIQUE (user_id, event_id)` constraint prevents the same account from registering for the same event twice. If team registration is implemented, model teams and team members explicitly rather than relying permanently on the example `team_members` JSON field.
- Store only password hashes, never plain-text passwords. Use a modern password-hashing library such as Argon2id or bcrypt.
- Validate event capacity and registration deadlines on the server, ideally inside a database transaction to avoid overbooking during simultaneous registrations.
- Store image files in object storage and save their URLs in the database; do not store large image binaries in ordinary table columns.
- Use migrations for schema changes and seed scripts for sample categories, events, and admin accounts.
- If payments are introduced, add a dedicated `payments` table and integrate a trusted payment provider. Never store card numbers or CVVs.

## 🔌 API Plan

Suggested REST endpoints (the exact routes can change with the implementation):

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| `POST` | `/api/auth/register` | Create participant account | Public |
| `POST` | `/api/auth/login` | Log in | Public |
| `POST` | `/api/auth/logout` | Log out | Authenticated |
| `GET` | `/api/events` | List published events | Public |
| `GET` | `/api/events/:slug` | Get event details | Public |
| `POST` | `/api/events` | Create an event | Admin |
| `PATCH` | `/api/events/:id` | Update an event | Admin |
| `DELETE` | `/api/events/:id` | Delete an event | Admin |
| `POST` | `/api/registrations` | Register for an event | Participant |
| `GET` | `/api/registrations/me` | View own registrations | Participant |
| `GET` | `/api/admin/registrations` | View/filter registrations | Admin / authorized coordinator |
| `GET` | `/api/schedule` | View schedule | Public |
| `GET` | `/api/announcements` | View published announcements | Public |
| `POST` | `/api/contact` | Submit a contact message | Public |

Use consistent JSON responses, appropriate HTTP status codes, server-side validation, rate limiting for public forms/authentication, and authorization checks on protected endpoints.

## 🔄 Development Workflow

1. Create a GitHub issue for each feature, task, or bug.
2. Assign an owner and label the issue (`frontend`, `backend`, `design`, `database`, `testing`, or `documentation`).
3. Create a feature branch from the main development branch.
4. Implement the task in small, reviewable commits.
5. Run linting and relevant tests locally.
6. Open a pull request and describe the changes.
7. Ask at least one teammate to review the code.
8. Resolve review comments and merge only after checks pass.
9. Update the project board and documentation.

### Suggested branch naming

```text
main
develop
feature/home-page
feature/event-registration
feature/admin-dashboard
fix/registration-validation
docs/update-readme
```

## 🧪 Testing Plan

| Test area | What to verify |
|---|---|
| UI testing | Layout, navigation, buttons, forms, and responsive breakpoints |
| Form validation | Required fields, email format, team size, and invalid input |
| API testing | Correct responses, status codes, validation, and error handling |
| Database testing | Relationships, constraints, duplicate prevention, and migrations |
| Authentication | Login, logout, password hashing, and protected routes |
| Authorization | Participants cannot access admin functions |
| Registration | Deadline, capacity, duplicate registration, and cancellation |
| Security | Input sanitization, rate limiting, secrets, and access control |
| Performance | Image sizes, loading time, and large event/registration lists |
| Compatibility | Current versions of Chrome, Firefox, Safari, and mobile browsers |
| Accessibility | Keyboard access, labels, contrast, focus indicators, and meaningful alt text |

## 🚀 Deployment Checklist

- [ ] Production environment variables are configured securely.
- [ ] Database migrations have been applied.
- [ ] Database backups are enabled.
- [ ] Frontend and backend use the correct production URLs.
- [ ] CORS allows only the intended frontend origin.
- [ ] HTTPS is enabled.
- [ ] Admin credentials are created securely and not committed to Git.
- [ ] Error logging and basic uptime monitoring are configured.
- [ ] Registration and admin workflows have been tested on the live site.
- [ ] A rollback or recovery plan is documented.

## 🤝 Team Responsibilities

Suggested workstreams; one person may own more than one depending on team size.

| Workstream | Responsibilities |
|---|---|
| Project Lead | Scope, task allocation, meetings, timeline, and integration |
| UI/UX Designer | Research, sitemap, wireframes, visual design, and usability |
| Frontend Developer(s) | Pages, components, responsive design, and API integration |
| Backend Developer(s) | API, business logic, authentication, and authorization |
| Database Owner | Schema, relationships, migrations, indexes, and seed data |
| QA / Tester | Test cases, bug reports, regression testing, and release checks |
| Documentation / Deployment | README, API docs, setup guide, hosting, and launch notes |

Keep a shared task board and record decisions so that everyone knows the current status and next action.

## 💻 How to Run Locally

The commands below assume the suggested React + Vite frontend, Express backend, and PostgreSQL database. Update them if the team selects a different stack.

### Prerequisites

- Node.js (current LTS version)
- npm
- PostgreSQL
- Git

### 1. Clone the repository

```bash
git clone https://github.com/<your-organization-or-username>/college-techfest-website.git
cd college-techfest-website
```

### 2. Install dependencies

```bash
cd client
npm install

cd ../server
npm install
```

### 3. Configure environment variables

Create `client/.env`:

```env
VITE_API_BASE_URL=http://localhost:5000/api
```

Create `server/.env`:

```env
PORT=5000
DATABASE_URL=postgresql://username:password@localhost:5432/techfest_db
SESSION_SECRET=replace_with_a_long_random_secret
CLIENT_ORIGIN=http://localhost:5173
```

Use `.env.example` files to document required variables. Never commit real `.env` files, passwords, API keys, or production secrets.

### 4. Create the database

Create a PostgreSQL database named `techfest_db`, then apply the project's migrations using the migration tool selected by the team.

### 5. Start the applications

In one terminal:

```bash
cd server
npm run dev
```

In another terminal:

```bash
cd client
npm run dev
```

Open the local frontend URL printed by Vite (typically `http://localhost:5173`). The backend example above runs on port `5000`.

> These commands are setup guidance. They will work once the corresponding scripts, dependencies, database configuration, and migrations have been added to the repository.

## 🌱 Git and Contribution Guidelines

We welcome contributions from all project team members.

- Keep commits focused and use descriptive messages.
- Avoid committing generated files, dependencies, local databases, or secrets.
- Do not push directly to `main`; use feature branches and pull requests.
- Test changes before requesting review.
- Update documentation when changing routes, APIs, setup steps, or database structure.
- Communicate before making breaking changes to shared components or schemas.

Example commit messages:

```text
feat: add event listing page
feat: implement participant registration
fix: prevent duplicate event registration
docs: update database schema
test: add event API validation tests
```

## 🔮 Future Enhancements

Possible additions after the MVP:

- QR-code based participant check-in.
- Automated confirmation emails and reminders.
- Digital participation certificates.
- Online payment integration, if the fest requires paid events.
- Live leaderboards and competition results.
- Waitlists for events that reach capacity.
- Team creation and invitation links.
- Downloadable registration reports.
- Progressive Web App (PWA) support.
- Analytics for registrations and event popularity.

## 📣 Project Communication

Use GitHub Issues and Pull Requests to track development work. Keep meeting notes, design decisions, API changes, and release notes in the `docs/` directory.

---

<p align="center">
  <strong>Built with teamwork, creativity, and code 💻</strong><br>
  <sub>College TechFest Website — bringing the campus tech community together.</sub>
</p>
