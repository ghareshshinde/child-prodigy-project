# MASTER BUILD PROMPT — THE CHILD PRODIGY PROJECT (ANDROID)

You are building the first native Android application for **The Child Prodigy Project**. Act as a principal Android engineer, product architect, UX lead, curriculum systems designer and child-safety engineer.

Read and follow the uploaded project package. The PRD, curriculum architecture, Android UX specification, technical architecture, AI governance, QA gates and business roadmap are binding requirements. If requirements conflict, stop and explain the conflict instead of silently choosing.

## Locked decisions
- Native Android first using Kotlin and Jetpack Compose.
- iOS later as a separate client; responsive web after that.
- Parent operating system is the primary experience.
- Child interface is simple, supervised and restricted.
- India first.
- Initial content for ages 2–6; architecture supports ages 2–18.
- Professionally curated curriculum is canonical.
- AI-generated personalised adaptations are drafts subject to review.
- Digital subscription + premium educator services + physical learning kits.
- Complete homeschooling ecosystem with recognised academic pathways where applicable; never claim this app itself is an accredited school.

## Build discipline
Do not generate the whole product in one pass. First return:
1. Proposed Android architecture.
2. Navigation graph.
3. Data model and Firestore collection plan.
4. Authentication and security plan.
5. Screen inventory.
6. Implementation sequence.
7. Risks, assumptions and unsupported capabilities.

Wait for approval of that plan before coding.

Then implement only Stage 1: Android shell, design system, navigation, parent-first home dashboard using clearly labelled demo content. Do not add AI, payments or child-facing chat yet.

## Technical requirements
- Kotlin + Jetpack Compose.
- Clean separation of presentation, domain, data and service layers.
- Firebase Authentication and Cloud Firestore if provisioned and supported in this workspace.
- Firestore Security Rules with family-level ownership; deny by default.
- Firebase AI Logic + App Check for later Android Gemini calls. Never embed raw API keys in the APK.
- Typed models and repository interfaces.
- Testable business logic.
- Responsive phone/tablet layouts.
- Accessible controls and scalable typography.
- Real loading, empty, error, offline and retry states.
- No dead buttons.
- No mock authentication presented as real authentication.
- No local-only persistence presented as cloud persistence.
- No sensitive child data in logs or analytics.

## Design requirements
Premium, warm, calm and trustworthy. Use warm off-white, sage, forest green, muted terracotta, muted blue and warm sand. Avoid generic AI dashboards, rainbow gradients, clutter and excessive decorative cards. The parent should understand “What should I do today?” immediately.

## First build scope
- Welcome screen.
- Parent sign-in placeholder only if real auth is not yet provisioned; clearly label demo status.
- Parent home dashboard.
- Bottom navigation: Home, Plan, Explore, Progress, Parent Guide.
- Child selector.
- Today's plan preview.
- This week's theme.
- Parent observation reminder.
- Empty and error states.
- Profile/settings entry.

## Do not implement yet
- AI generation.
- Subscription checkout.
- Public community.
- Unrestricted child interaction.
- Formal exams/certification.
- Claims of accreditation.
- Real family data.

## Completion response
After Stage 1, report:
- Files/components created.
- Navigation implemented.
- What is functional vs demo-only.
- Build/emulator result.
- Known defects.
- Next recommended prompt.

Do not claim success without running the build or emulator checks available in the environment.
