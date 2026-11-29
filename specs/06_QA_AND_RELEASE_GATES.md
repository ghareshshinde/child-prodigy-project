# QA Plan, Acceptance Tests and Release Gates

## Gate 0 — Architecture review

Pass only if:
- Native Android is the first target.
- Kotlin and Jetpack Compose are used.
- Parent is the primary user.
- Child experience is supervised and restricted.
- Backend and AI boundaries are clear.
- No false accreditation claims appear.
- Data model supports later clients.

## Gate 1 — Android shell

Tests:
- App launches on emulator.
- Navigation works.
- Back behaviour is predictable.
- UI adapts to phone and tablet sizes.
- Loading, empty and error states exist.
- Dynamic font size does not break layouts.
- TalkBack labels exist for key controls.

## Gate 2 — Parent onboarding and identity

Tests:
- Parent can sign up and sign in.
- Consent is not preselected.
- Parent can create, edit and delete own child profile.
- Parent can create more than one child profile.
- Logout clears protected screens and cached private data.
- A second family cannot access first family's profile.

## Gate 3 — Curriculum and activities

Tests:
- Only approved content appears to parents.
- Age filters work.
- Each activity has all mandatory fields.
- Safety notes are visible before starting.
- Activity variants are clearly distinguished.
- Content version is retained in activity sessions.
- Content is meaningfully differentiated by age band.

## Gate 4 — Planner

Tests:
- Parent can view weekly plan.
- Parent can reschedule, skip, replace or shorten activity.
- Parent edits persist.
- Missed activities do not generate shame or failure messaging.
- Plan does not overload the day with screen-based tasks.

## Gate 5 — Observation and portfolio

Tests:
- Parent can mark completed, partial or skipped.
- Parent can add an observation.
- Parent can edit and delete own observation.
- Evidence is linked to correct child, activity and competency.
- Attachment permissions are family-scoped.
- No automatic mastery promotion from completion alone.

## Gate 6 — Progress

Tests:
- Not observed is separate from developing.
- Progress states have plain-language explanations.
- Evidence dates and contexts are visible.
- No IQ, genius, rank or composite child score is shown.
- Two observations across occasions are required for independent demonstration.
- Transfer evidence is required for applied-in-new-context state.

## Gate 7 — AI

Tests:
- AI uses approved curriculum references.
- AI output validates against schema.
- Raw API key is not embedded in APK.
- App Check is configured for AI calls.
- Unsafe requests are refused.
- No diagnosis or giftedness label is generated.
- AI-generated content is clearly marked as draft.
- No full child-sensitive prompt is retained by default.
- Rate limits and cost controls exist.

## Gate 8 — Offline and sync

Tests:
- Cached approved plan is readable offline.
- Offline observation shows pending-sync state.
- Sync resumes after connectivity returns.
- Conflicts do not silently overwrite data.
- Logout removes access to cached family data.

## Gate 9 — Commercial features

Tests:
- Pricing is transparent.
- Subscription entitlement is verified server-side.
- Restore/cancel flows are clear.
- Child mode cannot purchase.
- Kit catalogue clearly distinguishes digital and physical products.
- No payment secrets are stored in client code.

## Gate 10 — Release readiness

Required sign-offs:
- Product owner.
- Academic/curriculum reviewer.
- Child safety reviewer.
- Privacy/legal counsel.
- Security reviewer.
- QA owner.
- Customer support/operations owner.

A successful AI Studio build or emulator preview is not a production release sign-off.

## Severity definitions

- P0: Security/privacy breach, child safety hazard, cross-family data exposure, unauthorised purchase, data loss.
- P1: Core parent journey blocked, wrong age content, unsafe activity, false progress status.
- P2: Major usability issue or broken secondary feature.
- P3: Cosmetic issue.

No P0 or P1 issue may remain open for pilot release.
