# Product Requirements Document (PRD)
## The Child Prodigy Project — Android Parent Operating System

**Status:** Build specification v1.0  
**Primary user:** Parent / guardian  
**Secondary users:** Supervised child, educator/reviewer, administrator  
**Initial release:** Ages 2–6, India

## 1. Product outcome

Enable a parent to plan and facilitate a child's home learning week, select age-appropriate activities, record observations, understand demonstrated competencies, and decide what to do next.

The MVP succeeds when a parent can complete this loop without needing to understand curriculum design:

**Plan → Facilitate → Observe → Record evidence → Review → Adapt next plan.**

## 2. Problem statements

Parents may:
- Be unsure what to teach at a given age.
- Lack confidence in explaining or facilitating activities.
- Spend excessive time finding disconnected resources.
- Struggle to understand progress beyond worksheets or test scores.
- Need flexible learning that fits family routines.
- Need credible academic guidance without misleading claims about accreditation.

## 3. Product principles

1. Parent-first, child-centred.
2. Play-based and experiential.
3. Curriculum is human-authored and reviewed; AI personalises within guardrails.
4. No IQ, genius, deficit or diagnostic labels.
5. Progress is represented by evidence and context, not a composite intelligence score.
6. Encourage movement, free play, sleep, family interaction and offline experiences.
7. Accessible, inclusive and suitable for varied Indian household contexts.
8. Privacy and child safety by design.

## 4. Personas and permissions

### Parent / guardian
Can create and manage their own account, child profiles, schedules, observations, evidence, subscriptions and AI requests. Can export or request deletion of family data.

### Child (supervised mode)
Can access only parent-selected activities and age-appropriate child-facing screens. No open-ended chatbot, public profile, social feed, ads, purchases or external links.

### Educator / reviewer
Can create drafts, review curriculum and AI-generated adaptations, add review notes, approve or reject content within assigned scope. Cannot browse unrelated family records.

### Administrator
Can manage roles, content workflow, taxonomy, support and aggregate analytics. Access to identifiable child data must be restricted, justified and audited.

## 5. MVP scope

### Must have
- Parent sign-in.
- Parent consent and privacy explanation.
- Multiple child profiles per parent.
- Age band and language selection.
- Home dashboard with today's plan.
- Curriculum browser.
- Activity detail with parent instructions, materials, duration and safety.
- Daily/weekly planner.
- Mark activity as completed / partially completed / skipped.
- Parent observation form.
- Competency evidence record.
- Progress view by learning pillar and competency.
- Parent journal / weekly review.
- Basic AI parent assistant grounded in approved content.
- Content approval status and curriculum version metadata.
- Secure persistence and family-level authorisation.
- Offline-friendly read access to downloaded plans and queued observation writes, if supported safely.

### Should have after core loop
- Multiple caregivers.
- Printable activity sheets.
- Parent reminders.
- Educator review workflow.
- Subscription entitlement.
- Learning kit catalogue.
- Local language content.
- Family export.

### Explicitly out of first release
- Direct-to-child unrestricted AI chat.
- Public child profiles or social network.
- Live video classrooms.
- Formal school management / attendance / examinations.
- Automated developmental diagnosis.
- Automated “giftedness” detection.
- Claims of NIOS/CBSE/ICSE accreditation or equivalence.
- International curriculum implementations.
- Marketplace for unvetted tutors.
- Ad targeting or behavioural advertising to children.

## 6. Core user journeys

### Journey A — First-time parent
1. Open app and understand product purpose.
2. Create parent account.
3. Read privacy summary and provide appropriate consent.
4. Create child profile using minimal data.
5. Select age band, home language(s), interests and parent goals.
6. View suggested weekly plan.
7. Start first activity.

### Journey B — Run an activity
1. Open activity from today's plan.
2. Read learning objective, materials, prep, parent steps and safety notes.
3. Facilitate offline activity.
4. Record outcome: completed, partially completed, skipped.
5. Record observable behaviour without judgement.
6. Optionally attach a work sample.
7. Save and return to dashboard.

### Journey C — Review progress
1. Open progress.
2. Select child and date range.
3. View evidence by competency and pillar.
4. Distinguish “not yet observed” from “not capable”.
5. Read weekly summary.
6. Accept, edit or dismiss next-step suggestions.

### Journey D — Ask AI for help
1. Parent opens assistant from an activity or dashboard.
2. App supplies relevant approved curriculum context and child profile fields necessary for the request.
3. AI returns parent-facing explanation, adaptation, questions to ask and safety notes.
4. Parent can save suggestion as a draft activity.
5. Any new activity generated by AI remains unapproved until reviewed if it is to enter shared curriculum.

## 7. Functional requirements

### Parent and family
- Authentication must be real, not mocked, before pilot with real families.
- Parent owns all child profiles.
- Profile editing and deletion are available.
- Do not require exact birth date if age band is sufficient.
- Separate legal consent records from ordinary profile preferences.

### Curriculum
- Each curriculum item has version, author/reviewer, age band, pillar, competency, objective, prerequisites, estimated duration, materials, instructions, safety notes, variants and evidence guidance.
- Parent sees only published content.
- Draft and review content is not exposed to families.
- Content changes must not silently rewrite historical observations.

### Planner
- A parent can accept, edit, reschedule or remove suggested activities.
- Avoid overloading a day; provide a flexible weekly rhythm.
- Plans should include offline and movement-rich activities.
- No rigid developmental deadlines.

### Assessment and progress
- Evidence must include date, activity, competency, context, observer and optional notes/artifact.
- Progress states: Introduced; Developing; Demonstrated with support; Demonstrated independently; Applied in a new context.
- “Not observed” is distinct from “not demonstrated”.
- A single observation must not automatically promote a child to mastery.
- Parents can correct or delete their own entries.

### AI
- Parent-facing only for initial release.
- Must use approved curriculum retrieval where possible.
- Must cite or identify the activity/competency context used inside the app.
- Must disclose when evidence is insufficient.
- Cannot diagnose or make high-stakes decisions.
- AI-created content is labelled “AI draft” and cannot become canonical content without review.
- Enforce output schema and validate safety fields.

## 8. Non-functional requirements

- Kotlin + Jetpack Compose native Android.
- Modular architecture with separation of UI, domain, data and AI layers.
- Firebase Authentication and Cloud Firestore if AI Studio provisions them successfully.
- Firestore Security Rules must enforce parent ownership and role scopes.
- Firebase AI Logic + App Check for Android Gemini calls; never embed raw Gemini API keys in APK.
- Offline cache for approved content; queued writes must handle conflicts.
- Accessibility: scalable text, screen-reader labels, contrast and touch targets.
- App must handle loading, empty, offline, error and retry states.
- Crash reporting and analytics must avoid sensitive child content.
- All network and AI requests must be observable without logging child personal data.

## 9. Success metrics

### Activation
- Parent completes onboarding.
- Parent opens first weekly plan.
- Parent completes or records first activity within seven days.

### Engagement
- Weekly active families.
- Planned activities started and completed.
- Parent observations recorded.
- Weekly review completion.

### Retention
- Week 4 and month 3 family retention.
- Reasons for inactivity and cancellation.

### Educational experience
- Evidence records across competencies.
- Parent-reported confidence and usability.
- Demonstrated application in a new context, where observable.
- Expert review of content quality.

Do not optimise for screen time, number of taps, or number of AI messages.

## 10. Acceptance definition

The MVP is not accepted unless the end-to-end parent loop works with persistent data, secure family isolation, realistic curriculum seed content, and tested error/offline states. A beautiful UI with mock data does not satisfy the PRD.