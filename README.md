# Cyclone Shelter Availability System

A responsive emergency-information web application concept for helping people discover cyclone shelters and understand their reported occupancy status. It also provides administrative workflows for maintaining shelter information.

## Features
- Interactive map with shelter markers
- Shelter availability and occupancy indicators
- Distance-aware shelter discovery
- Filters for availability status
- Shelter details and contact information
- Administrative shelter and occupancy management
- Dashboard summaries and periodic refresh
- Responsive interface for desktop and mobile

## Technology Stack
| Area | Technology |
|---|---|
| Frontend | React 18, TypeScript, Vite |
| Styling | Tailwind CSS, shadcn/ui |
| Maps | Leaflet, React-Leaflet |
| Data / backend integration | Supabase |
| Testing | Vitest |

## Getting Started

### Prerequisites
- Node.js 18 or later
- npm
- A Supabase project if using the hosted database integration

### Install
```bash
git clone https://github.com/Mitesh575/CYCLONE-SHELTER-SYSTEM.git
cd CYCLONE-SHELTER-SYSTEM
npm install
```

### Configure
Create a local `.env` file and add the Supabase settings expected by the application. Use placeholders in documentation; never commit real keys.

### Run locally
```bash
npm run dev
``
Use the local URL printed by Vite.

### Build and test
```bash
npm run build
npm test
``

## Project Structure
```
src/
├── components/       # Reusable UI and shelter/map components
├── hooks/            # Application hooks and data access
├── integrations/     # Supabase client and generated types
├── lib/              # Shared utilities and domain logic
└── pages/            # Public, admin, and dashboard screens
supabase/
└── migrations/       # Database schema migrations
public/               # Static assets
``

## Important Limitations
This project is an information and coordination prototype, not an official emergency dispatch service. Availability is only as reliable as the data source and its update frequency. During an actual cyclone, follow official government and disaster-management instructions and verify shelter status with authorities before travelling.

## Roadmap
- Improve data freshness and auditability
- Add role-based access control and secure admin authentication
- Add accessibility and low-bandwidth improvements
- Document deployment and database migration steps