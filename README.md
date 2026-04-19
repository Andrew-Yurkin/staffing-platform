# Staffing Platform

Production-level web platform for staffing / outstaffing company.

The project is built as a real commercial product and used by real users.
Main goals:
- Public marketing website (landing + вакансии)
- Admin panel for vacancy management
- Full production infrastructure (testing, CI/CD, monitoring)

---

## Tech Stack

### Core
- Next.js (App Router)
- TypeScript
- TailwindCSS

### Backend & Infrastructure
- Supabase (PostgreSQL, Auth, Storage)
- Prisma ORM
- Vercel (deployment)

### Forms & Validation
- react-hook-form
- zod

### Testing
- Jest (unit)
- React Testing Library (components)
- Playwright (e2e)

### Code Quality
- ESLint
- Prettier
- Husky + lint-staged

### Monitoring & Analytics
- Sentry
- Analytics (Google Analytics / Plausible)

## Project Architecture

The project follows a simplified Feature-Sliced Design approach.

src/
  app/        → Next.js routing (pages, layouts)
  shared/     → shared libs, ui-kit, configs
  entities/   → business entities (vacancy, user)
  features/   → user actions (create/edit vacancy)
  widgets/    → large page sections
  styles/     → global styles

Why this structure:
- scalable
- avoids spaghetti components
- easy onboarding for new developers

## Development Rules

This project is developed as a production application.

### Branch strategy

We use a simplified Git Flow:

- main → production branch
- dev → integration branch
- feature/* → feature branches

Example:
feature/add-vacancy-form
feature/setup-auth

### Commit convention

We use Conventional Commits.

Examples:
feat: add vacancy creation form
fix: correct vacancy validation
chore: update dependencies
refactor: move api layer
test: add login e2e test


Why:
- readable history
- automatic changelog (future)
- clear CI logs

## Code Quality

Before every commit automatically runs:

- ESLint
- Prettier
- lint-staged

Bad code cannot be committed.

Run manually:
npm run lint
npm run format
npm run typecheck

## Testing Strategy

We follow the testing pyramid.

Unit tests:
- business logic
- utils
- validation

Component tests:
- React components
- user interactions

E2E tests:
- authentication
- vacancy CRUD
- vacancy visibility on public site

## Environment Variables

All secrets are stored in .env.local (never commit).

Future variables:
- Supabase keys
- Database URL
- Sentry DSN
- Analytics ID

## CI/CD

On every Pull Request:
- lint
- prettier check
- typecheck
- tests
- build

After merge to main:
- automatic deploy to Vercel

Preview deployments are created for each PR.