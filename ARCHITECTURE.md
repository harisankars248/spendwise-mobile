# SpendWise Mobile: structure

React Native, Expo and TypeScript are accepted (ADR 0003). Everything else here is proposed.

| Folder | Holds | May import |
|---|---|---|
| `app/` | Screens and navigation, grouped by domain. Screens stay thin | `components/`, `core/`, `platform/` |
| `components/shared/` | Reusable UI parts | `components/theme/`, `core/` |
| `components/theme/` | Colours, spacing, typography | nothing from features |
| `components/providers/` | React Context providers for shared client state | `core/`, `platform/` |
| `platform/` | Secure storage, permissions, notifications, lifecycle, files. The only code that touches the operating system | `core/` types |
| `core/api/` | The one HTTP client: auth, refresh, version refusal, errors | `core/config/`, `core/types/` |
| `core/queries/`, `core/hooks/` | Server data and shared hooks | `core/api/` |
| `core/formatting/`, `core/validation/` | Money and date display, input rules. No money arithmetic | `core/types/` |
| `core/i18n/`, `core/types/`, `core/config/` | Translations, types, build configuration | - |
| `tests/` | Tests (the library is not chosen) | any |

`core/` imports nothing from React Native.

**Domain logic** goes in `core/<area>/<domain>/`, for example `core/queries/budgets/` or
`core/validation/transactions/`. Create a folder only when its story is built.

Feature code goes in a domain folder, created when its story is built:
`app/<domain>/` and `components/<domain>/`. Domains: auth, profile, accounts, categories,
transactions, budgets, goals, bills, safe-to-spend, dashboard, reports, privacy, assistant;
later capture and insights.

Rules for money, sign-in, reminders, privacy and accessibility are in the workspace repository:
`mobile/AGENTS.md` and `docs/architecture/repository-structure.md`.
