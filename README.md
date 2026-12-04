# Noteworks

An iOS note-taking app for students. Write handwritten notes with Apple Pencil, organize them by course, and share with classmates at your school through a community feed.

## Features

- **Handwritten notes**: a PencilKit canvas with multi-page notes, page history and PDF import/export
- **Course spaces**: notes grouped by course, with courses looked up from your school's catalog
- **Community feed**: posts, comments, likes, hashtags and media uploads, with posts from your own school shown first
- **AI study tools** (Gemini-powered edge functions):
  - *Smart Organize* turns a note into structured sections and bullet points
  - *Gap Detect* compares your notes against another source (e.g. lecture slides) and lists topics you missed
- **Accounts**: email/password, Apple and Google sign-in, password reset and onboarding

## Tech stack

| Layer | Tech |
| --- | --- |
| iOS app | Swift, SwiftUI, PencilKit (iOS 18.2+) |
| Backend | Supabase: Postgres, Auth, Storage, Edge Functions (Deno/TypeScript) |
| AI | Google Gemini |
| Monorepo | pnpm workspaces + Turborepo |

## Repository layout

```
Noteworks/
├── apps/
│   └── ios/                 # Xcode project (Noteworks.xcodeproj)
├── packages/
│   ├── shared-types/        # TypeScript types: DB schema, API, models
│   └── supabase/            # Supabase config, migrations, seed, edge functions
├── scripts/                 # Codegen and seeding scripts
├── docs/                    # Setup guides and API docs
└── .github/workflows/       # CI (migration + type generation check)
```

## Getting started

### Prerequisites

- Node.js 18+ and [pnpm](https://pnpm.io) 8
- Docker Desktop (for running Supabase locally)
- Xcode 16+ (for the iOS app)

### Backend

```bash
pnpm install
cp packages/supabase/.env.example packages/supabase/.env.local   # fill in your keys
pnpm db:start          # start local Supabase (Postgres, Auth, Studio, ...)
pnpm db:reset          # apply migrations and seed data
pnpm types:sync        # generate TypeScript + Swift types from the schema
```

The edge functions that call Gemini need `GEMINI_API_KEY` set in your Supabase function secrets.

### iOS app

Open `apps/ios/Noteworks/Noteworks.xcodeproj` in Xcode and run the `Noteworks` scheme. The Supabase project URL and anon key are set in `Core/Networking/SupabaseConfig.swift`; point them at your own project if needed.

## Useful scripts

Run these from the repository root:

| Command | Description |
| --- | --- |
| `pnpm db:start` / `pnpm db:stop` | Start / stop local Supabase |
| `pnpm db:reset` | Reset the local DB, re-run migrations and re-seed (destructive) |
| `pnpm db:migrate` | Push migrations to the linked database |
| `pnpm studio` | Open Supabase Studio |
| `pnpm types:sync` | Regenerate database types and Swift models |
| `pnpm seed:schools` | Seed the schools table |

## Documentation

More detailed guides are in [`docs/`](docs):

- [Monorepo documentation](docs/Monorepo_Documentation.md)
- [Repo setup guide](docs/Noteworks_Repo_Setup_Guide.md)
- [OAuth setup](docs/OAuth_Setup_Guide.md)
- [Auth & onboarding (frontend)](docs/Frontend_Auth_and_Onboarding_Guide.md)
- [Community posts API](docs/Community_Posts_Guide.md)
- [Database schema](docs/database-schema-diagram.md)
- [Manual testing guide](docs/Manual_Testing_Guide.md)
