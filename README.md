# SpendWise Mobile

The Android and iOS app for **SpendWise**, a personal expense and budget tracker. SpendWise helps people record and understand their money, control spending, plan budgets, reach savings goals and make better financial decisions. It is for college students, early-career and working professionals, and anyone who wants more control over their money.

The backend is a separate repository, [spendwise-api](https://github.com/harisankars248/spendwise-api).

> **Status: not built yet.** The folder structure and an empty entry point exist ([ARCHITECTURE.md](ARCHITECTURE.md)). There are no screens, navigation, dependencies or build configuration, so it cannot run yet.

## Principles

- **Correct before clever.** The server calculates every financial figure; the app displays it.
- **The user is in control.** Anything captured automatically is a draft until the user confirms it.
- **Private by design.** Collect little, protect it, and let users export and delete their data.
- **Not an adviser.** SpendWise gives no personalised investment advice.

## Scope

| Release | Features |
|---|---|
| First release | Sign-up and profile; cash, bank, card and wallet accounts; categories; income, expenses, transfers and card bill payments; history and search; budgets; savings goals; recurring bills and reminders; Safe-to-Spend; dashboard and reports; data export and account deletion; AI consent and a finance assistant |
| Later | Draft review, receipt scanning, voice entry, month-end forecast, what-if simulator, spending analysis, insights, decision history |

A web application is deferred, not cancelled.

## Technology

**Approved:** React Native, Expo and TypeScript.

**Proposed, not yet approved:**

| Library or service | Intended use |
|---|---|
| TanStack Query | Server data and caching |
| react-i18next | Translations |
| Navigation, test and state libraries | To be proposed at design |

Every new dependency, native module or external service needs approval first. **Expo's build services need separate approval**, including the paid ones.

## Architecture

The app is a client of the SpendWise REST API. The design below is planned.

```
screens and components
        |
core/  (API client, queries, formatting, validation, translations)
        |  HTTPS, JSON, /api/v1
   spendwise-api
```

- `core/` imports nothing from React Native, so a later web app can reuse it.
- Only `platform/` touches the operating system (secure storage, permissions, notifications, files).
- **Money** is received and sent as decimal strings with a currency. The app does no financial arithmetic.
- **Reminders** are scheduled by the phone from a plan the server provides. There is no server push in the first release.
- **Sign-in:** the access token stays in memory and the refresh token in OS secure storage.
- **AI** calls go through the backend. The app holds no provider keys or other secrets.

## Planned structure

```
app/          screens and navigation, by domain
components/   feature components and shared primitives
platform/     secure storage, permissions, notifications, lifecycle, file sharing
core/         API client, generated types, queries, formatting, validation, translations
```

These folders exist and are otherwise empty. Domain logic will be grouped as `core/<area>/<domain>/`.

## Setup and development

### Available now

Only cloning the repository:

```powershell
git clone https://github.com/harisankars248/spendwise-mobile.git
```

### Planned (these do not work yet)

They become available when the project is scaffolded. Script names may change then.

```powershell
npx expo start
```
```powershell
npm run lint
```
```powershell
npm run typecheck
```
```powershell
npm run test
```

Supported Node.js and operating system versions, install steps and configuration are not decided. Building for iOS from Windows needs a cloud build service or a Mac.

## Backend API integration

- REST under `/api/v1`, JSON over HTTPS.
- The API's OpenAPI document is the contract; TypeScript types are to be generated from it. The generator is not yet chosen or approved.
- Money looks like `{"amount": "1250.50", "currency": "INR"}`.
- Requests that create records carry an `Idempotency-Key`; updates carry the record version.
- The app sends its platform and version, and shows an update screen if the server says it is too old.

These conventions are proposed and are finalised per feature at design.

## Development status

| Item | State |
|---|---|
| Product requirements | Written |
| Specifications for epics 001 to 008 | Approved, except stories waiting on outside decisions |
| Specifications for epics 009 to 024 | Pending approval |
| React Native, Expo and TypeScript | Approved |
| Technical design | Not started |
| Folder structure and entry point | Created |
| Business functionality | Not started |

## Upcoming work

1. **Design** for the project foundation.
2. **Phase 0 checks**, required before full implementation:
   - Android and iOS builds on real phones
   - Secure token storage
   - Screen readers and large system text
   - Money formatting and decimal input on the oldest supported versions
   - Long list performance
3. Dependency and build configuration, and CI.
4. Sign-up, accounts and recording money, then planning features, reports and the assistant.

Product documents, specifications and decision records are kept in the SpendWise workspace repository.
