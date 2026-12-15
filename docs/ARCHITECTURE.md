
# A Moment — Technical Architecture

## 1. Architecture Overview

A Moment is planned as a client-side web application with Progressive Web App capabilities.

The initial MVP does not require a custom backend, user database, or external AI API.

## 2. Planned Technology Stack

| Layer | Technology |
| --- | --- |
| UI | React |
| Language | TypeScript |
| Build Tool | Vite |
| Styling | Tailwind CSS |
| Routing | React Router |
| Localization | i18next |
| PWA | vite-plugin-pwa |
| Validation | Zod |
| Unit Testing | Vitest |
| Component Testing | React Testing Library |
| E2E Testing | Playwright |
| Accessibility Testing | axe-core |

Dependencies should remain minimal.

## 3. Application Structure

Planned structure:

public/
  icons/
  sounds/
  manifest.webmanifest

src/
  app/
  components/
  features/
    grounding/
    breathing/
    mind-unload/
    sensory-reset/
    gentle-reminders/
  pages/
  content/
  hooks/
  lib/
  services/
  locales/
    th/
    en/
  styles/
  types/

tests/
  unit/
  components/
  e2e/

docs/

.github/
  ISSUE_TEMPLATE/

## 4. Architectural Principles

- Feature-based organization.
- Reusable UI components.
- Strong TypeScript typing.
- Semantic HTML.
- Minimal global state.
- Separation of content and presentation.
- No unnecessary external dependencies.
- Testable business logic.

## 5. State Management

Use local component state for activity-specific interactions wherever possible.

Mind Unload must use temporary in-memory state only.

Do not persist Mind Unload content to browser storage or send it to external services.

Settings may use local browser storage for approved non-sensitive preferences.

## 6. PWA and Offline Strategy

The application should provide:

- Web App Manifest.
- Service Worker.
- Static asset caching.
- Offline application shell.
- Responsive layouts.

The service worker must not cache personal Mind Unload content.

Offline behavior must be tested on supported browsers.

## 7. Accessibility

Target: WCAG 2.2 AA.

Requirements include:

- Keyboard navigation.
- Visible focus states.
- Semantic controls.
- Screen-reader labels.
- Sufficient contrast.
- Reduced motion support.
- No autoplay audio.
- Adequate touch target sizes.

## 8. Testing Strategy

Unit tests:

- Timers.
- Activity progression.
- Pause and resume.
- Skip and exit behavior.
- Content selection.

Component tests:

- Form behavior.
- Navigation.
- Accessible labels.
- User controls.

E2E tests:

- Complete activity flows.
- Offline application access.
- Language switching.
- Mind Unload data handling.

Privacy tests:

- Verify Mind Unload content is not persisted.
- Verify Mind Unload content is not transmitted.
- Verify service worker does not cache private activity content.

## 9. Security and Maintenance

- Keep dependencies updated.
- Review dependency licenses.
- Avoid unnecessary third-party scripts.
- Validate external inputs.
- Review privacy implications of every new feature.
- Run automated checks before releases.

## 10. Development Workflow

Development should proceed incrementally:

1. Project foundation.
2. Core navigation and Grounding Mode.
3. Remaining four modules.
4. Accessibility and localization.
5. PWA and offline support.
6. Testing and public release.

Do not implement the entire product in one unreviewed change.

## 11. Architecture Status

This document describes the intended architecture.

It must be updated when the actual implementation makes a significant architectural change.
