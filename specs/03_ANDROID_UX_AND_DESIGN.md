# Android UX, Navigation and Design Specification

## 1. Product experience

A complete parent operating system with a simple, supervised child learning interface. The parent is the primary operator. The child should not need to navigate complex menus, manage an account, make purchases or interact with an unrestricted AI system.

## 2. Android platform direction

- Native Android application.
- Kotlin.
- Jetpack Compose.
- Material 3 foundations, customised to the brand.
- Responsive layouts for phones and tablets.
- Architecture designed to share domain models and backend contracts with later iOS and web clients.
- Do not assume Google AI Studio generates iOS; iOS is a separate future client.

## 3. Brand and visual direction

Brand: The Child Prodigy Project  
Tagline: Fun ways to help children learn, think and grow.

Visual style:
- Premium, warm, trustworthy and calm.
- Warm off-white backgrounds.
- Muted forest green, sage, terracotta, muted blue and warm sand.
- Clear typography and generous spacing.
- Selective illustration, not visual clutter.
- Avoid rainbow gradients, generic AI templates and excessive icon cards.
- Strong contrast, large tap targets and scalable text.
- Friendly without looking infantile; suitable for parents of children across age groups.

## 4. Primary parent navigation

Use bottom navigation:
1. Home
2. Plan
3. Explore
4. Progress
5. Parent Guide

Profile, settings, subscription and support live under a clearly labelled account area.

## 5. Required screens and behaviours

### Welcome
- Brand and mission.
- Explain parent-guided learning.
- Clear sign-in / create account actions.
- No exaggerated claims.

### Parent account and consent
- Explain what data is collected and why.
- Separate terms acceptance, privacy acknowledgement and legally required consent.
- No preselected consent.
- Parent can review privacy information later.

### Child profile
- Nickname or first name.
- Age band; exact date of birth optional unless truly required.
- Interests.
- Language(s).
- Parent goals.
- Accessibility preferences only if parent voluntarily provides them and product has a clear need.
- Avoid asking for diagnosis or sensitive data.

### Home
The screen must answer “What should I do today?” quickly:
- Selected child.
- Today's flexible plan.
- Continue activity.
- This week's theme.
- Parent observation reminder.
- Short progress insight.
- Next suggested step.

### Plan
- Week overview and daily cards.
- Parent can reschedule, skip, replace or shorten an activity.
- Show realistic duration and materials.
- Do not frame missed activities as failure.

### Explore
- Search and filters by age, pillar, indoor/outdoor, materials and duration.
- Each card shows age suitability and whether adult supervision is required.
- Only approved content appears.

### Activity detail
- Objective.
- Why it matters (plain language; avoid unsupported neuroscience claims).
- Materials and preparation.
- Adult steps.
- Child prompt.
- Safety/supervision.
- Easier and challenge options.
- Observable evidence.
- Start / mark complete / save for later.

### Activity reflection
- Completed / partially completed / skipped.
- What did the child do? What did the child say or show?
- Was help needed?
- What interested the child?
- Optional work sample.
- Do not force numeric scoring.

### Progress
- Competency map by pillar.
- State labels and dated evidence.
- Filter by time.
- Clear “not yet observed” state.
- No peer comparisons, IQ scores or global “prodigy score”.

### Parent guide / AI assistant
- Parent-facing.
- Contextual entry from an activity.
- Suggested questions and adaptations.
- Clear indication when advice is AI-generated.
- Save as draft; AI suggestions do not automatically become approved curriculum.

### Weekly review
- Activities attempted.
- Competencies with new evidence.
- Parent notes.
- Child interests and questions.
- Suggested next week.
- Parent can edit before saving.

### Child supervised mode
- Parent selects activity and starts child view.
- Large, simple controls.
- No account settings, purchases, external links, social features or open-ended chat.
- Exit requires parent action or an adult gate.
- No autoplay loops designed to maximise screen time.

## 6. UX states

Every screen must include relevant:
- Loading state.
- Empty state with useful next action.
- Error state with retry.
- Offline state.
- Permission-denied state.
- Success confirmation.
- Destructive-action confirmation.

## 7. Accessibility and inclusion

- Dynamic font sizing.
- TalkBack labels and semantic roles.
- High-contrast text.
- Touch targets suitable for adults and supervised child use.
- Avoid relying on colour alone.
- Support varied motor, sensory and communication needs.
- Language-ready layouts; do not hardcode text into images.

## 8. UX acceptance tests

- A first-time parent can create a profile without help.
- Parent can find today's plan within two taps after login.
- Parent can understand how to facilitate an activity without reading external instructions.
- Parent can record an observation in under two minutes.
- Parent can identify what evidence supports a progress state.
- Parent can edit or delete an observation.
- Child mode has no route to purchases, account data or unrestricted AI.
