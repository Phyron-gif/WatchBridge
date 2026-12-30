# WatchBridge

WatchBridge is a personal web-development project exploring how a community platform could bring together local safety reporting and access to jobs, internships, training, and other opportunities.

The current repository contains an early-stage frontend prototype built with React. It demonstrates the main user journeys and interface components; it is not yet a complete, production-ready reporting or opportunity-management service.

## Project overview

The prototype is organised around two needs:

- **Community safety:** provide an interface where people can describe and report local incidents.
- **Access to opportunities:** present job, internship, fellowship, training, and related listings in one place.

## Implemented in the current frontend

- Landing page with introductory content and navigation.
- Login and sign-up interface with client-side form validation.
- Incident-reporting form with incident type, location, description, and evidence-upload fields.
- Opportunity listing interface with search and category/location/type filter controls.
- Reusable React components for navigation, page sections, opportunity cards, and report-form elements.
- Client-side routing between the main pages.

## Current limitations

This is a frontend prototype. The following functionality is not connected to a backend service:

- **Authentication:** the login/sign-up form updates local React state only. It does not create accounts, verify credentials, or persist sessions.
- **Incident reports:** submitting the form displays a confirmation message in the browser. Reports are not transmitted to a server or stored in a database.
- **GPS:** the location button is currently a visual control; browser geolocation is not connected.
- **Safety map:** the page is a placeholder and does not currently display a map or incident locations.
- **Opportunities:** the listings are hardcoded demonstration data. They are not live vacancies, and their sample dates should not be treated as current openings.
- **File uploads:** the evidence field is part of the interface; files are not uploaded to a server.

These limitations are stated so the repository accurately reflects the current implementation.

## Technology

- React
- JavaScript (ES modules)
- Vite
- React Router
- Tailwind CSS
- React Hook Form
- React Icons
- Sonner (toast notifications)

## Run locally

### Requirements

- Node.js
- npm

### Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/Phyron-gif/WatchBridge.git
   cd WatchBridge
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm run dev
   ```

4. Open the local URL printed by Vite in your terminal.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build the frontend for production |
| `npm run preview` | Preview a production build locally |
| `npm run lint` | Run ESLint |

## Project status

WatchBridge is an individual frontend project and an early-stage prototype. The repository documents the interface and client-side interactions currently present in the code. Backend integration, persistent data storage, real authentication, live opportunity data, and a functional safety map remain future development work.

---

Built as a personal project by Tracy-Phyron Jinor.
