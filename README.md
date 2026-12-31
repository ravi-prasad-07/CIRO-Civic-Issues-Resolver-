# CIRO – Civic Issues Resolver

**A smarter way to report, track, and resolve civic issues.**

[![Project](https://img.shields.io/badge/Project-Open%20Innovation-blue)](https://github.com/ravi-prasad-07/CIRO-Civic-Issues-Resolver-)
[![Frontend](https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript-3178C6)](https://react.dev/)
[![Styling](https://img.shields.io/badge/Styling-Tailwind%20CSS-06B6D4)](https://tailwindcss.com/)

## About the Project

CIRO (Civic Issues Resolver) is an AI-assisted full-stack web application designed to make reporting and resolving civic problems easier, faster, and more transparent.

Citizens often face problems such as damaged roads, overflowing garbage, broken streetlights, blocked drainage systems, and water supply disruptions. However, reporting these problems and tracking their resolution can be difficult.

CIRO aims to bridge this gap by providing a centralized platform where citizens can report civic issues, share supporting evidence, track complaint progress, and stay informed about resolution updates.

The platform will also incorporate AI-assisted features to summarize complaints and identify potentially duplicate reports, helping authorities manage incoming complaints more efficiently.

## Project Objectives

- Provide citizens with an accessible platform to report civic issues.
- Improve transparency in complaint management.
- Allow citizens to track the status of reported issues.
- Help authorities organize, prioritize, and manage complaints.
- Encourage community participation through issue support.
- Use AI to assist with complaint summarization and duplicate detection.

## Key Features

### 1. Issue Reporting
- Submit civic complaints with descriptions.
- Upload photographs as supporting evidence.
- Select an appropriate complaint category.
- Provide the location of the reported issue.

### 2. Issue Tracking
- Generate a unique tracking ID for every complaint.
- Track complaint status.
- View complaint updates and resolution history.

### 3. Authority Dashboard
- View and manage submitted complaints.
- Review and prioritize reported issues.
- Assign complaints to responsible departments.
- Update complaint statuses.

### 4. Community Support
- Allow citizens to support existing complaints.
- Highlight frequently reported civic problems.
- Help authorities identify recurring community issues.

### 5. Notifications
- Notify citizens when complaints are acknowledged.
- Provide updates when complaints are assigned.
- Inform citizens when complaints are resolved.

### 6. AI-Assisted Features
- Generate short summaries of submitted complaints.
- Identify potentially duplicate reports.
- Assist authorities in organizing complaints.

AI suggestions will support decision-making, while authorized officials retain responsibility for final decisions.

## Technology Stack

| Technology | Purpose |
|---|---|
| React | Frontend development |
| TypeScript | Type safety and maintainable code |
| Vite | Frontend development environment |
| Tailwind CSS | Responsive UI styling |
| React Router | Client-side navigation |
| Node.js | Backend runtime |
| Express.js | Backend API development |
| PostgreSQL | Relational database |
| JWT | Authentication |
| Gemini API | AI-assisted features |
| Git & GitHub | Version control and collaboration |
| Vercel | Frontend deployment |
| Render | Backend deployment |

## Project Architecture

```text
                 CIRO APPLICATION
                        |
          +-------------+-------------+
          |                           |
      FRONTEND                     BACKEND
          |                           |
   React + TypeScript             Node.js
          |                           |
      Tailwind CSS                Express.js
          |                           |
     React Router              RESTful APIs
          |                           |
          +------------+--------------+
                       |
                   PostgreSQL
                       |
                AI Integration
                   Gemini API
```

## Project Structure

```text
CIRO-Civic-Issues-Resolver/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── layouts/
│   │   ├── routes/
│   │   ├── types/
│   │   ├── utils/
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   └── index.css
│   └── package.json
│
├── backend/
│   └── src/
│       ├── config/
│       ├── controllers/
│       ├── middleware/
│       ├── models/
│       ├── routes/
│       ├── services/
│       └── server.ts
│
├── docs/
│   └── wireframes/
│
└── README.md
```

## Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/ravi-prasad-07/CIRO-Civic-Issues-Resolver-.git
```

### 2. Navigate to the Frontend

```bash
cd CIRO-Civic-Issues-Resolver-/frontend
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start the Development Server

```bash
npm run dev
```

Open the local URL provided by Vite in your browser.

## UI/UX Design

The application wireframes and interface designs are created using Figma.

**Figma Design:** [CIRO – Civic Issues Resolver](https://www.figma.com/design/4u7mifCYKjv7Zq5Q8W6DHG/CIRO)

## Development Roadmap

The project is planned to be developed over 10 weeks.

| Phase | Planned Work |
|---|---|
| Week 1 | Project ideation, selection, and initial documentation |
| Week 2 | Figma wireframes and React frontend skeleton |
| Week 3 | Frontend UI development and responsive design |
| Week 4 | Backend setup and API development |
| Week 5 | Database design and integration |
| Week 6 | Authentication and role-based access |
| Week 7 | Complaint reporting and tracking |
| Week 8 | Authority dashboard and community support |
| Week 9 | AI integration, testing, and debugging |
| Week 10 | Deployment, documentation, and final presentation |

## Project Goals

The ultimate goal of CIRO is to create a transparent and accessible civic issue management platform that connects citizens with responsible authorities and encourages community participation in improving public services.

## Author

**Ravi Prasad**

GitHub: [ravi-prasad-07](https://github.com/ravi-prasad-07)

## License

This project is developed as part of an internship project under the Open Innovation category.
