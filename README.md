# Aviation Maintenance Tracker

A React + Node.js application to record aircraft maintenance events and track which airport each event is happening at.

## Features
- Dashboard listing all maintenance records
- Search by aircraft registration
- Filter by status (SCHEDULED / IN_PROGRESS / COMPLETED) and by airport
- Sort by start date
- Detail view for a single maintenance record
- "Log Maintenance" form (creates records)
- "Mark as Completed" action (updates state)
- Airport reference list with search
- Loading, empty, and error states throughout
- Responsive layout (mobile → desktop)
- Accessible labels, ARIA attributes, keyboard focus styles

## Tech Stack
- **Frontend:** React 18 + Vite
- **Backend:** Node.js + Express
- **Database:** SQLite (file-based, zero setup)
- **Data:** Bundled airport reference JSON (offline-capable)

## Prerequisites
- Node.js **18 or newer** (`node -v`)
- npm **9 or newer** (`npm -v`)
- No database server required. No API keys required.

## Installation

### 1. Clone or unzip the project
```bash
cd aviation-maintenance-tracker
