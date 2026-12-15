
# A Moment — Privacy Principles

## 1. Our Commitment

A Moment is designed around privacy-first principles.

Our goal is to provide useful self-help activities without requiring users to create accounts or share personal emotional information.

This document describes the intended privacy architecture. It must be reviewed against the actual implementation and hosting environment before public release.

## 2. No Account Required

The application is designed to work without:

- User registration.
- Email address.
- Password.
- User profile.
- Account-based synchronization.

## 3. Mind Unload Privacy

Mind Unload may contain personal or sensitive thoughts.

Therefore:

- Text should remain in temporary in-memory state.
- Text must not be saved to localStorage.
- Text must not be saved to IndexedDB.
- Text must not be transmitted to an application server.
- Text must not be sent to third-party AI services.
- Text should be cleared when leaving the activity.

This behavior must be verified through implementation and testing.

## 4. Local Preferences

The application may store limited preferences locally, such as:

- Theme.
- Language.
- Sound preference.
- Reduced motion preference.
- Favorite reminder IDs.

These preferences should not contain personal emotional content.

The application must clearly document the storage mechanism used.

## 5. No Behavioral Tracking

The product does not plan to include:

- Emotional activity tracking.
- Advertising SDKs.
- Behavioral profiling.
- Third-party AI analysis of user content.
- Unnecessary analytics.

Any future proposal to introduce analytics or external services must undergo privacy review.

## 6. Offline Support

The application is intended to support offline use through Progressive Web App capabilities.

Offline caching should be limited to application assets and approved static content.

Personal Mind Unload content must not be cached by the service worker.

## 7. Hosting and Browser Considerations

Even when an application does not operate its own backend, its hosting provider, browser, network, or device environment may process technical information.

Actual hosting logs, browser storage, caching, and third-party requests must be reviewed before launch.

Do not promise absolute anonymity or zero data processing without evidence.

## 8. Third-Party Services

The MVP does not require third-party AI APIs or advertising services.

Any future external integration must be documented and reviewed for privacy, security, and user consent.

## 9. Changes to This Policy

This document will be updated whenever application behavior or data handling changes.

The published privacy policy must accurately describe the deployed application.
