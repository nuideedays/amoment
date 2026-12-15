
# A Moment — Product Specification

Version: 1.0
Project Status: In Development
Product Type: Open-source Mental Wellness Toolkit
Platform: Responsive Web App + Progressive Web App (PWA)

## 1. Product Vision

A Moment aims to make practical self-help activities accessible to everyone through a simple, private, and low-pressure digital experience.

The product helps users pause, reconnect with the present moment, and approach everyday stress or overwhelming thoughts through short guided activities.

Tagline:

**Pause. Breathe. Be Here.**

## 2. Product Positioning

A Moment is:

- Free and open source.
- Privacy-first.
- Accessible without an account.
- Designed for everyday self-help.
- Mobile-first and responsive.
- Intended to support offline use.

A Moment is NOT:

- A medical device.
- A diagnostic tool.
- A replacement for therapy or professional care.
- An AI therapist.
- A social network.
- An emergency response service.

## 3. Target Users

People who want simple self-help activities when experiencing:

- Everyday stress.
- Overwhelming thoughts.
- Difficulty focusing on the present moment.
- Emotional tension.
- A need for a short mental reset.

The product should remain inclusive and avoid assuming a user's diagnosis, background, or circumstances.

## 4. Product Principles

### Instant Access
Users should be able to start an activity without creating an account or completing a questionnaire.

### No Pressure
Users can pause, skip, stop, or leave at any time.

### No Judgment
Use supportive language without blame, shame, or toxic positivity.

### Privacy First
Do not send personal emotional activity or Mind Unload content to a server.

### User Control
Sound, animation, duration, and interaction preferences should remain under user control.

### Accessibility
Design toward WCAG 2.2 AA.

### Evidence-Informed
Use established public self-help principles while creating original explanations and interfaces.

## 5. MVP Scope

The MVP consists of five modules.

### 5.1 Grounding Mode

Purpose:
Help users reconnect with their immediate surroundings.

Planned activities:

- 5-4-3-2-1 Grounding.
- Quick Grounding.
- Physical Grounding.

Requirements:

- Clear, one-step-at-a-time guidance.
- Visible progress.
- Pause, skip, and exit controls.
- Alternative options when a sensory activity is uncomfortable or unavailable.
- No requirement to close the eyes.

### 5.2 Breathing Mode

Purpose:
Offer optional, gentle breathing guidance.

Planned features:

- Visual breathing animation.
- Text guidance.
- Optional sound.
- Duration options: 1, 2, and 5 minutes.
- Pause and stop controls.

Initial UX defaults:

- Inhale: 3 seconds.
- Exhale: 4 seconds.
- No breath holding.
- Default duration: 2 minutes.

These values are UX defaults, not medical prescriptions.

Safety requirements:

- Never force deep breathing.
- Never require breath holding.
- Users should follow their natural comfort.
- Stop the activity if dizziness, discomfort, or distress occurs.

### 5.3 Mind Unload

Purpose:
Give users a private space to write down and organize thoughts.

Planned flow:

1. Write what's on your mind.
2. Name the thought or concern.
3. Separate facts from worries.
4. Identify what is within your control.
5. Choose one small next step.

Privacy requirements:

- Keep text in temporary in-memory state.
- Do not store content in localStorage or IndexedDB.
- Do not send content to a server.
- Clear content when leaving the activity.
- Make clear to users that content is temporary.

### 5.4 Sensory Reset

Purpose:
Help users notice their immediate environment.

Planned activities:

- Visual awareness.
- Sound awareness.
- Touch awareness.
- Body awareness.
- Environment awareness.

Requirements:

- Allow users to skip any activity.
- Do not require touching objects.
- Do not require smells or tastes.
- Do not require closing the eyes.
- Provide alternatives when an activity is unsuitable.

### 5.5 Gentle Reminders

Purpose:
Provide supportive, non-judgmental messages.

Planned categories:

- Self-Compassion.
- Permission to Rest.
- Difficult Moments.
- Letting Go.
- Small Steps.
- Acceptance.

Planned features:

- Random reminder.
- Next reminder.
- Favorite reminder.
- Copy reminder.
- Thai and English content.

Content should avoid toxic positivity, unrealistic promises, and judgmental language.

## 6. User Journey

Home
→ Select a Tool
→ Start Activity
→ Follow Guidance
→ Pause / Skip / Continue
→ Finish or Exit
→ Optional Reflection
→ Return Home

Users must be able to exit without completing an activity.

## 7. Main Screens

1. Home.
2. Grounding Mode.
3. Breathing Mode.
4. Mind Unload.
5. Sensory Reset.
6. Gentle Reminders.
7. Activity Complete.
8. Settings.
9. Safety & Help.
10. About.

Safety & Help should be accessible from every main activity.

## 8. Localization

Initial languages:

- Thai (th).
- English (en).

All user-facing content should be structured for localization rather than hard-coded into components.

## 9. Out of Scope for MVP

- User accounts.
- Social networking.
- Public profiles.
- Mood tracking.
- AI chatbot or AI therapist.
- Diagnosis or treatment recommendations.
- Cloud synchronization of personal emotional content.
- Advertising.
- Paid subscriptions.
- Marketplace.

## 10. MVP Acceptance Criteria

The MVP should not be considered complete until:

- All five modules work as specified.
- Users can pause, skip, and exit activities.
- Mind Unload content is not persisted or transmitted.
- Breathing activities have appropriate stop and comfort controls.
- Thai and English content is available.
- Core screens are responsive.
- Keyboard and screen-reader usability are tested.
- Reduced motion is respected.
- Core application assets are available offline where supported.
- Automated tests pass.
- Safety and privacy documentation matches actual implementation.
 
