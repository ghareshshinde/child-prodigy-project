# Data and Technical Architecture

## 1. Target architecture

**Android client**
- Kotlin + Jetpack Compose.
- MVVM or similarly clear presentation/domain separation.
- Repository pattern.
- Typed domain models.
- Local persistence/cache for approved content and queued parent observations where safe.

**Backend**
- Firebase Authentication for parent identity.
- Cloud Firestore for family, curriculum, plan and evidence data.
- Firebase Security Rules for per-family access.
- Cloud Functions or trusted server-side components for privileged operations, subscriptions, moderation and aggregation.
- Firebase AI Logic + App Check for Gemini calls from Android.
- Never embed a raw Gemini API key in the APK.
- Crash/performance analytics configured to avoid child personal data.

**Later clients**
- iOS and web use the same backend contracts and domain model.
- Do not couple business logic to Compose UI.
- Keep platform-specific code at the client layer.

## 2. Core entities

### Parent
- `parentId`
- `displayName`
- `email`
- `authProvider`
- `createdAt`
- `status`

### Family
- `familyId`
- `ownerParentId`
- `caregiverIds`
- `createdAt`
- `status`

### ChildProfile
- `childId`
- `familyId`
- `nickname`
- `ageBand`
- `dateOfBirth` (optional; avoid if age band suffices)
- `languageCodes`
- `interests`
- `parentGoals`
- `createdAt`
- `updatedAt`
- `profileStatus`

### ConsentRecord
- `consentId`
- `familyId`
- `parentId`
- `noticeVersion`
- `purpose`
- `consentStatus`
- `capturedAt`
- `withdrawnAt`
- `captureMethod`

### Pillar
- `pillarId`
- `name`
- `description`
- `version`

### Competency
- `competencyId`
- `pillarId`
- `name`
- `description`
- `ageBandGuidance`
- `observableIndicators`
- `version`
- `reviewStatus`

### CurriculumTheme
- `themeId`
- `ageBand`
- `quarter`
- `month`
- `title`
- `description`
- `learningIntentions`
- `version`
- `status`

### Activity
- `activityId`
- `title`
- `summary`
- `ageBands`
- `pillarIds`
- `competencyIds`
- `learningObjective`
- `prerequisites`
- `materials`
- `preparation`
- `parentSteps`
- `childPrompt`
- `durationMinutes`
- `setting`
- `screenRequirement`
- `safetyNotes`
- `supervisionLevel`
- `accessibilityAdaptations`
- `easierVariation`
- `challengeVariation`
- `observableEvidence`
- `parentReflectionPrompt`
- `contentStatus`
- `reviewerId`
- `reviewedAt`
- `version`
- `sourceNotes`

### WeeklyPlan
- `planId`
- `familyId`
- `childId`
- `weekStartDate`
- `themeIds`
- `plannedActivityIds`
- `parentEdits`
- `status`
- `createdAt`
- `updatedAt`

### ActivitySession
- `sessionId`
- `familyId`
- `childId`
- `activityId`
- `activityVersion`
- `plannedAt`
- `startedAt`
- `endedAt`
- `completionStatus`
- `facilitatorParentId`

### ParentObservation
- `observationId`
- `familyId`
- `childId`
- `sessionId`
- `competencyIds`
- `observationText`
- `supportLevel`
- `context`
- `interestNotes`
- `createdBy`
- `createdAt`
- `updatedAt`
- `visibility`
- `deletedAt`

### EvidenceArtifact
- `artifactId`
- `familyId`
- `childId`
- `observationId`
- `storagePath`
- `mediaType`
- `createdAt`
- `retentionStatus`

### CompetencyEvidence
- `evidenceId`
- `familyId`
- `childId`
- `competencyId`
- `observationId`
- `progressState`
- `evidenceSummary`
- `contextType`
- `observedAt`
- `reviewStatus`

### AIInteraction
- `interactionId`
- `familyId`
- `parentId`
- `childId` (optional, minimum necessary)
- `contextActivityId` (optional)
- `requestType`
- `promptVersion`
- `modelId`
- `outputStatus`
- `createdAt`
- `safetyOutcome`
- Do not retain full prompt/response by default if it contains child personal data; define minimal retention and redaction.

### ContentReview
- `reviewId`
- `contentId`
- `reviewerId`
- `reviewType`
- `decision`
- `notes`
- `reviewedAt`
- `contentVersion`

## 3. Firestore collection strategy

Suggested top-level collections:
- `families/{familyId}`
- `families/{familyId}/children/{childId}`
- `families/{familyId}/plans/{planId}`
- `families/{familyId}/sessions/{sessionId}`
- `families/{familyId}/observations/{observationId}`
- `families/{familyId}/evidence/{evidenceId}`
- `curriculum/pillars/{pillarId}`
- `curriculum/competencies/{competencyId}`
- `curriculum/themes/{themeId}`
- `curriculum/activities/{activityId}`
- `contentReviews/{reviewId}` (restricted)
- `users/{parentId}`

Do not rely on client-side filtering as an authorisation mechanism.

## 4. Security rules — required logic

- Authenticated parent can read/write only family records where they are owner or explicitly authorised caregiver.
- Child profiles inherit family access, not global access.
- Parent cannot write to canonical curriculum collections.
- Only authorised reviewer/admin roles can create or publish curriculum.
- Admin access must be role-based and auditable.
- Storage rules must mirror Firestore family ownership.
- Deny by default.
- Test cross-family access attempts.
- Never expose admin claims or reviewer-only drafts to ordinary clients.

AI Studio-generated Security Rules must be inspected and tested; do not accept broad authenticated-user access.

## 5. AI request flow

1. Parent initiates request.
2. Client sends request type and minimum required context.
3. Retrieve relevant approved activity, competency and safety metadata.
4. Construct prompt with system policy and structured context.
5. Call Gemini through Firebase AI Logic + App Check for Android.
6. Validate response schema.
7. Run safety and age-suitability checks.
8. Return parent-facing output with source activity/competency references.
9. If content is new, mark as AI draft and require reviewer approval before canonical publication.
10. Store only minimal interaction metadata.

## 6. Offline and sync

- Cache only published curriculum and parent-selected plans.
- Parent observations can be queued locally if encrypted and tied to authenticated family.
- Resolve concurrent edits using timestamps and explicit conflict handling.
- Do not silently overwrite parent observations.
- On logout, clear locally cached family-specific information as appropriate.
- Clearly show when content or observations are not yet synced.

## 7. Architecture decision record

**Decision:** Native Android first, Kotlin + Jetpack Compose.  
**Backend preference:** Firebase Authentication + Firestore + Firebase AI Logic/App Check, subject to actual AI Studio provisioning and review.  
**Reason:** Native Android is the locked first platform; Firebase provides identity, persistence and protected AI integration in the documented AI Studio flow.  
**Consequence:** iOS and web clients will be separate implementations against shared domain/API contracts.  
**Risks:** Vendor coupling, usage costs, Firestore data modelling constraints, and AI-generated security rules requiring expert review.
