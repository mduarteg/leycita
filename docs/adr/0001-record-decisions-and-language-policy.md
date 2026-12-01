# 0001. Record decisions as ADRs and set the project's language policy

- **Status:** Accepted
- **Date:** 2026-11-30

## Context

LeyCita serves Spanish-speaking users in Mexico, and its source material, the Federal
Labor Law, is in Spanish. The project is also open source and a public portfolio, so
the people reading the code, the decisions and the history are often English speakers.

Without an explicit rule, the repository would drift into a mix of languages, and the
reasoning behind design choices would be lost in chat logs and commit messages.

## Decision

We will record architecturally significant decisions as ADRs in `docs/adr/`, using the
format in [`template.md`](template.md) (after Michael Nygard). ADRs are numbered and
immutable: a changed decision gets a new ADR that supersedes the old one.

We will use these languages:

- **English:** source code, identifiers, comments, tests, commit messages, pull
  requests and ADRs.
- **Bilingual (Spanish first, then English):** the README.
- **Spanish:** user-facing product text (answers, UI copy, legal notice) and legal
  domain terms that have no exact English equivalent, such as *finiquito*,
  *aguinaldo* or *transitorio*. In code they keep their Spanish name, without
  accents, rather than a loose translation.

## Consequences

- Reviewers and contributors who don't speak Spanish can follow the code and the
  reasoning behind it.
- Domain terms stay faithful to the law, at the cost of mixing a few Spanish nouns
  into English code (for example, `FiniquitoCalculator`).
- The README has to be kept in sync in two languages.
- Writing an ADR adds a small cost to each significant decision, which is paid back
  when the decision is questioned later.
