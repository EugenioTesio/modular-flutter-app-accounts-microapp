# Accounts Micro App Constitution

The **local** constitution of the Accounts micro app, which owns the user's accounts and everything the product shows about them. It adds to the [global constitution](https://github.com/EugenioTesio/modular-flutter-app-container/blob/main/.specify/memory/constitution.md) (`.specify/memory/constitution.md` in the container repository), and never relaxes it.

**Extends**: global constitution 1.x

Accounts has no code and no specification yet. Most rules apply what the approved specifications decided to Accounts' role. The ones marked **Proposed** were drafted with this file, and no specification covers them yet. Merging this file accepts them. The addresses below are the examples those specifications use, not a final list.

## Core Principles

### I. The One Source of Account Data

- Accounts is the only micro app that reads account data from the backend. Others MUST get it through Accounts' endpoints and screens.
- What Accounts gives is what the owner decided to publish. An answer MUST NOT expose a backend answer as it is.
- Accounts MUST NOT know who asks. It never imports, names, or treats a consumer differently.

```mermaid
flowchart LR
    backend[("Accounts backend")] --> accounts["Accounts"]
    accounts -->|"data endpoint<br/>/accounts/v1/balances"| transfers["Transfers"]
    accounts -->|"widget endpoint"| home["Home"]
    accounts -->|"screen with a result<br/>account picker"| transfers
```

### II. Published Schemas Are Promises

- Every endpoint lives under `/accounts/v<N>/`, and its documentation MUST state its parameters, its answer, and every exception it can return.
- Within a version, an answer may only gain optional fields. Anything else is a new version, and both are served until every consumer has moved.
- A missing or malformed parameter MUST answer 400, and an unexpected error 500 with no internal detail.

```mermaid
flowchart TD
    change["Change to an answer"] --> q{"Can today's consumer<br/>keep working unchanged?"}
    q -->|"yes, a new optional field"| same["Same version"]
    q -->|"no"| next["New version under /v2/"]
    next --> both["Serve both versions"]
    both --> moved{"Every consumer<br/>has moved?"}
    moved -->|"no"| both
    moved -->|"yes"| remove["Remove the old version,<br/>as a breaking release"]
```

### III. Accounts Decides Who May See What

- Accounts checks access itself, on every request, through its own backend. A caller's word is never enough.
- With nobody signed in it answers 400 with `unauthenticated`, and for data the user may not see, 400 with `forbidden`.
- **Proposed**: an answer MUST NOT reveal whether an account the user can't see exists.
- **Proposed**: when the session ends or another user signs in, everything kept for the previous user MUST be dropped.

### IV. Money Is Exact

**Proposed**, from the integer cents that the container's conventions use in their example.

- An amount MUST be an integer in the currency's smallest unit, together with its currency. Floating-point numbers are not allowed.
- An amount is formatted only where it is shown, in the user's language.

**Rationale**: a rounding error in an account balance is a defect the user sees.

### V. Account Data Is Personal Data

- Balances, account numbers, holder names, and movements MUST NOT appear in a log, an analytics event, a crash report, or an exception's message.
- **Proposed**: an account id in a path or an event MUST be opaque. An account number is never used as an id.
- **Proposed**: an account number is shown in full only where the user asked to see it.

### VI. Screens Stand Alone

- Each route, such as `/accounts/details/:accountId`, MUST open from a deep link with only its path, and load the rest.
- A screen that returns a result, such as an account picker, documents the result map, and treats a dismissed screen as cancelled.

## Local Constraints

- The id is `accounts`, routes start with `/accounts`, and stored keys belong to Accounts only.
- The example shows every published endpoint, screen, and widget, with each documented outcome.

## Open Decisions

These are undecided on purpose. Accounts' first specification settles them, and this file is amended with the result:

1. The features: accounts, cards, movements, and which of them come first.
2. The list of published endpoints, screens, and widgets.
3. Whether balances are kept on the device, for how long, and in which store.
4. The backend, and what the example uses until it exists.

## Governance

The global constitution's rules on precedence, amendments, versioning, and compliance apply. A change to this file goes through a pull request in this repository.

**Version**: 1.0.0 | **Ratified**: 2026-12-22 | **Last Amended**: 2026-12-22
