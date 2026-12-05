Rachit Kumar Mohanty — Curved VHS Archive

An interactive, retro-inspired digital portfolio styled as a curved VHS tape archive. Built with React, TypeScript, and Vite, this project showcases software engineering and systems architecture work through tactile VHS cassette interfaces, custom cursor interactions, and editorial detail sheets.

✨ Features

Curved VHS Tape Interface (VhsTapeFace.tsx): Interactive VHS cassette sleeves and labels representing individual engineering projects.

Editorial & Detail Sheets (DetailSheet.tsx, EditorialSheets.tsx): Deep-dive project breakdowns, architectural overviews, and curated editorial views.

Custom Cursor & Navigation (CustomCursor.tsx, TopBar.tsx): Bespoke pointer interactions and a persistent top navigation bar for seamless browsing.

Featured Engineering Case Studies:

Edge Beacon

Stream Pipeline

Cache Monolith

Distributed Mesh

Integrated Resume Access: Direct access to an embedded, link-verified PDF resume.

🛠️ Tech Stack

Framework: React (TypeScript)

Build Tool: Vite

Styling: Custom CSS (src/index.css)

Language: TypeScript (tsconfig.json)

📂 Project Structure

rachit-kumar-mohanty-—-curved-vhs-archive/
├── public/
│   └── assets/
│       └── aistudio/
│           └── tcs_resume_all_links_working_f4941d6c.pdf
├── src/
│   ├── assets/
│   │   └── images/
│   │       ├── cover_cache_monolith_1795252450966.jpg
│   │       ├── cover_distributed_mesh_1795252450703.jpg
│   │       ├── cover_edge_beacon_1795252449900.jpg
│   │       └── cover_stream_pipeline_1795252450693.jpg
│   ├── components/
│   │   ├── CustomCursor.tsx
│   │   ├── DetailSheet.tsx
│   │   ├── EditorialSheets.tsx
│   │   ├── TopBar.tsx
│   │   └── VhsTapeFace.tsx
│   ├── data/
│   │   └── projects.ts
│   ├── App.tsx
│   ├── index.css
│   └── main.tsx
├── .env.example
├── index.html
├── metadata.json
├── package.json
├── tsconfig.json
└── vite.config.ts


🚀 Getting Started

Prerequisites

Node.js (v18.0.0 or higher recommended)

npm or yarn

Installation

Clone or extract the repository:

cd rachit-kumar-mohanty-—-curved-vhs-archive


Install dependencies:

npm install


Configure environment variables:
Copy the example environment file and populate any required keys:

cp .env.example .env


Start the development server:

npm run dev


Open your browser and navigate to the local URL provided by Vite (typically http://localhost:5173).

📦 Building for Production

To create an optimized production build:

npm run build


To preview the production build locally:

npm run preview


🎨 Customization

Updating Projects: Edit src/data/projects.ts to add, remove, or modify project metadata, descriptions, and links.

Cover Artwork: Replace or add cover images inside src/assets/images/ and reference them in projects.ts.

Resume: Replace the PDF file in public/assets/aistudio/ and update its reference path if the filename changes.

📄 License

This project is open for personal and portfolio reference. All rights reserved by Rachit Kumar Mohanty.
