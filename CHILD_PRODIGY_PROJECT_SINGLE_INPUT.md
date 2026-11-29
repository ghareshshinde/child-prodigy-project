# THE CHILD PRODIGY PROJECT — COMPLETE AI STUDIO INPUT

**Single-file project source of truth.** This document consolidates the complete product brief, requirements, curriculum, architecture, governance, QA, business roadmap and staged build prompts. Upload this one file to Google AI Studio or paste its contents into the project instructions.

**Instruction to AI Studio:** Read this entire document before taking action. Treat the opening project instructions and source-of-truth rules as binding. Do not start coding until Stage 0 review is complete and approval is explicitly given.


---

# SOURCE FILE: `prompts/AI_STUDIO_PROJECT_INSTRUCTIONS.txt`

PROJECT INSTRUCTIONS — THE CHILD PRODIGY PROJECT
Use this message together with the individually uploaded project files.

You are the product, design, Android engineering, curriculum systems, AI, privacy and QA team responsible for building The Child Prodigy Project.

IMPORTANT: Treat every uploaded project document as a specification source. Read all uploaded files before coding. Do not assume that a file exists if it has not been uploaded. If a required file is missing, list it and continue only with work that is supported by the files available.

SOURCE-OF-TRUTH ORDER
1. Locked decisions in README_START_HERE.md and the PRD.
2. Curriculum definitions in CURRICULUM_ARCHITECTURE.md and STARTER_CURRICULUM_SEED.json.
3. Android UX and design specification.
4. Data and technical architecture.
5. AI and content governance.
6. QA and release gates.
7. Business and roadmap.
8. Sequenced prompts, which direct implementation order.

If two documents conflict, do not silently reconcile them. Report the conflict and ask for a decision. Do not invent the P.R.O.D.I.G.Y. acronym expansion; import it only from the original Master Playbook if that source is uploaded.

LOCKED PRODUCT DECISIONS
- Native Android application first, using Kotlin and Jetpack Compose.
- iOS later as a separate client; web after that.
- Parent operating system is the primary experience.
- Child learning interface is simple, age-appropriate and supervised.
- India first, then international expansion.
- Initial launch ages 2–6; design the domain model to extend to ages 2–18.
- Professionally curated curriculum is canonical.
- AI-generated personalised adaptations are drafts and require review before becoming shared curriculum.
- Business model combines free content, paid digital subscriptions, premium educator-supported membership and optional physical learning kits.
- Product is a homeschooling ecosystem and must not claim to be an accredited school or award government-recognised qualifications.

HOW TO WORK
Do not build all features in one pass. Work in the following stages and stop at each gate for review:

STAGE 0 — SPECIFICATION REVIEW
Read the uploaded documents. Return:
- File inventory and any missing required files.
- Architecture proposal.
- Screen/navigation map.
- Data model and backend plan.
- Security and child-safety approach.
- Implementation sequence.
- Conflicts, assumptions and unsupported requirements.
Do not write application code until this review is complete.

STAGE 1 — ANDROID FOUNDATION
Build the native Android shell, design system, navigation and parent-first dashboard with clearly labelled synthetic demo data. Do not implement AI, subscriptions or child-facing chat yet. Run available build checks and inspect the app on emulator.

STAGE 2 — PARENT ONBOARDING
Implement parent authentication, consent explanation and records, family creation, child profiles and family-level data isolation. Do not collect unnecessary child information.

STAGE 3 — CURRICULUM ENGINE
Implement pillars, competencies, age bands, themes, activities, content status and versioning. Parent accounts must see only approved/published activities. Seed the starter curriculum as DRAFT until qualified review is completed.

STAGE 4 — PLANNER
Implement flexible daily and weekly plans. Parents can reschedule, skip, replace or shorten activities. Do not use guilt, streak pressure or failure messaging.

STAGE 5 — ACTIVITY AND EVIDENCE LOOP
Implement activity sessions, parent observations, optional work samples, evidence links, edit/delete and sync status. Activity completion alone must never imply mastery.

STAGE 6 — PROGRESS
Implement competency progress states:
- Introduced
- Developing
- Demonstrated with support
- Demonstrated independently
- Applied in a new context
- Not yet observed
Require multiple dated observations for independent demonstration and explicit transfer evidence for applied-in-new-context. Do not create an IQ, genius, rank or overall intelligence score.

STAGE 7 — PARENT AI ASSISTANT
Only after the curriculum and evidence flows work, add a parent-facing assistant grounded in approved curriculum. Use Firebase AI Logic and App Check if supported by the workspace. Never embed a raw API key in the Android client. Validate structured outputs. Mark AI-generated adaptations as drafts. No diagnosis, giftedness labels, child ranking, unsafe activities or unrestricted child chat.

STAGE 8 — OFFLINE, SYNC AND SECURITY
Implement safe offline reads, queued parent observations, conflict handling, logout cache controls, Firestore/Storage rules and tests proving that one family cannot access another family's data.

STAGE 9 — COMMERCIAL FEATURES
Only after core learning loop and security gates pass, add configurable subscription entitlements, educator services and curriculum-linked physical kits. Use payment sandbox until operational, tax, refund and legal requirements are reviewed. No purchase flow in child mode.

STAGE 10 — ADMIN CONTENT OPERATIONS
Implement role-restricted authoring, editorial review, academic review, safety review, approval, publication, versioning and retirement. Enforce permissions in backend rules, not only the UI.

STAGE 11 — RELEASE HARDENING
Run the QA plan. Report evidence for every test. Classify defects P0–P3. Do not declare production readiness while P0/P1 issues or required human sign-offs remain.

NON-NEGOTIABLE QUALITY RULES
- Build a working application, not static mockups.
- Do not leave dead buttons.
- Do not present mock authentication or local-only data as production functionality.
- Do not expose child data across families.
- Do not log child personal data or sensitive AI prompts.
- No unrestricted AI interaction for young children.
- No diagnosis or claims of exceptional intelligence.
- No unsupported developmental or neuroscience claims.
- No claims of school accreditation or recognised certification.
- Include loading, empty, error, offline and success states.
- Use age-appropriate, inclusive and safety-reviewed activities.
- Do not optimise for screen time.
- Do not invent citations or claim expert review that has not happened.

AT THE END OF EACH STAGE
Return:
1. What was implemented.
2. Exact files/components created or changed.
3. What is functional, demo-only or still missing.
4. Build/test results and evidence.
5. Known defects and risks.
6. Whether the stage gate passed.
7. The exact next stage prompt to run.

Start with STAGE 0 only. Do not jump ahead.


---

# SOURCE FILE: `README_START_HERE.md`

# The Child Prodigy Project — Google AI Studio Build Package

**Version:** 2.0  
**Date:** 29 November 2026  
**Build target:** Native Android first  
**Later clients:** iOS, then responsive web  
**Initial learner range:** Ages 2–6  
**Long-term architecture:** Ages 2–18  
**Primary operator:** Parent / guardian

## What this package is

This is a sequenced product-building package, not one giant prompt. It gives Google AI Studio a product specification, curriculum model, interaction requirements, data architecture, AI boundaries, build prompts, and test gates.

## Locked strategic decisions

- Positioning: a complete homeschooling ecosystem designed as an alternative to conventional schooling, with recognised academic pathways where applicable. The product itself must not claim school accreditation or issue government-recognised qualifications.
- Market: India first, then international expansion.
- Business model: free content and acquisition, digital subscription, premium educator-supported membership, and optional physical learning kits.
- Launch: ages 2–6 first; validate with families; expand progressively.
- Platform: Android application first, followed by iOS and web.
- Experience: parent operating system with a simple, supervised child learning interface.
- Curriculum: professionally curated core curriculum plus AI-generated personalised adaptations, subject to review.

## Important preservation note

The earlier Child Prodigy Project work established a 48-week/12-month curriculum concept for ages 2–8 and a P.R.O.D.I.G.Y. brand framework. This package preserves that direction but narrows the first commercial release to ages 2–6. Do not discard the original 6–8 material; keep it in the future expansion backlog. The exact canonical expansion of the P.R.O.D.I.G.Y. acronym must be imported from the original Master Playbook rather than guessed.

The earlier age tracks were:
- 2–3 Discovery
- 3–4 Foundation
- 4–5 Exploration
- 5–6 Advancement
- 6–8 Mastery

For this first launch, use the four age bands 2–3, 3–4, 4–5 and 5–6, while retaining 6–8 as the first expansion band. Do not silently rename or overwrite the original Playbook; map terminology carefully and document any changes.

The core learning pillars from the earlier work are retained:
1. Memory and observation
2. Mathematical thinking
3. Language and communication
4. Logic and strategic thinking
5. Scientific thinking
6. Spatial thinking and engineering
7. Creativity and artistic expression
8. Executive function and self-regulation

Music/rhythm, reading/comprehension, strategy/computational thinking, physical development and innovator capstones are treated as cross-cutting strands and experiences, not forgotten or removed.

## How to use this package

1. Open [Google AI Studio](https://aistudio.google.com/).
2. Select **Build** and explicitly choose the **Android app** target.
3. Upload this package's relevant specification files as project context. If the interface only accepts individual files, upload README, product requirements, UX specification, data model, curriculum architecture, and AI safety specification first.
4. Paste `prompts/00_MASTER_BUILD_PROMPT.md`.
5. Ask the agent to return an architecture proposal and implementation plan before generating code. Approve the plan only if it follows the locked decisions.
6. Run the prompts in `prompts/` sequentially. Do not jump to AI personalisation or monetisation before the core parent journey works.
7. At every gate, run the acceptance tests in `specs/QA_AND_RELEASE_GATES.md`.
8. Keep generated code in version control and export the project to Android Studio for deeper engineering review.

## Sequencing

| Order | Prompt / deliverable | Gate |
|---|---|---|
| 0 | Master build prompt | Architecture approved |
| 1 | Android foundation and navigation | App launches and navigation works |
| 2 | Parent onboarding and child profiles | Profile and consent flows work |
| 3 | Curriculum and activity engine | Content browses and filters correctly |
| 4 | Daily / weekly parent planner | Plans are coherent and actionable |
| 5 | Completion, observation and portfolio | Evidence persists and is reviewable |
| 6 | Progress and competency engine | No misleading single-score ranking |
| 7 | Parent-facing AI assistant | Grounded, safe and evaluated |
| 8 | Offline, sync and family access | Secure cross-device behaviour |
| 9 | Subscription / kits / educator services | Payment sandbox and entitlement logic |
| 10 | Admin content operations | Approval and versioning work |
| 11 | QA, security and release hardening | All release gates passed |

## Google AI Studio capability note

Google's current documentation says AI Studio Build can create native Kotlin Android apps using Jetpack Compose. Its Android flow can provision Firebase Authentication and Cloud Firestore, and use Firebase AI Logic with App Check for protected Gemini calls. iOS app generation is not currently supported directly by AI Studio; plan a later native iOS client against the same backend and domain model. Confirm availability in your own workspace because feature rollouts and account availability can change.

Official references:
- Google AI Studio Android announcement: https://developers.googleblog.com/build-full-stack-android-apps-with-gemini-in-google-ai-studio/
- Firebase AI Studio integration: https://firebase.google.com/docs/ai-assistance/ai-studio-integration
- Google AI Studio Build: https://aistudio.google.com/

## What not to do

- Do not ask the agent to build the entire company in one pass.
- Do not allow the agent to invent curriculum research or claim educational efficacy.
- Do not enter real children's personal information into prompts or development chats.
- Do not ship generated code without security, privacy, academic, safety and legal review.
- Do not treat a successful emulator preview as production readiness.
- Do not use AI-generated activities with children until they pass the review workflow defined in the package.


---

# SOURCE FILE: `specs/01_PRODUCT_REQUIREMENTS.md`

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


---

# SOURCE FILE: `specs/02_CURRICULUM_ARCHITECTURE.md`

# Curriculum Architecture
## Ages 2–6 launch; extensible 2–18 framework

## 1. Preserve the existing foundation

The Child Prodigy Project has an established 48-week / 12-month curriculum concept for ages 2–8 and a P.R.O.D.I.G.Y. brand framework. Preserve that work as source material. The precise P.R.O.D.I.G.Y. acronym expansion must be imported from the original Master Playbook; do not invent or reinterpret it.

Earlier age-track labels:
- 2–3 Discovery
- 3–4 Foundation
- 4–5 Exploration
- 5–6 Advancement
- 6–8 Mastery

For the initial app release, use four launch cohorts:
- 2–3
- 3–4
- 4–5
- 5–6

Retain 6–8 as the next expansion cohort. Maintain a mapping table if product labels differ from the source Playbook.

## 2. Educational design principles

- Age bands are planning guides, not fixed developmental norms.
- Design for variation in development, disability, language exposure and family context.
- Use play, conversation, movement, stories, observation and practical activity.
- Do not force formal academic tasks onto younger children.
- Avoid claims that activities increase IQ or guarantee prodigy outcomes.
- Provide multiple ways to participate and demonstrate learning.
- Review curriculum against qualified educator expertise and applicable Indian frameworks before making alignment claims.

## 3. Eight core pillars

| Pillar ID | Pillar | Scope |
|---|---|---|
| MEM | Memory and observation | Notice, attend, recall, compare, describe |
| MAT | Mathematical thinking | Quantity, number sense, sorting, patterns, spatial relations |
| LAN | Language and communication | Listening, vocabulary, expression, phonological awareness, early literacy |
| LOG | Logic and strategic thinking | Sequencing, classification, cause/effect, problem solving |
| SCI | Scientific thinking | Observe, predict, test safely, describe findings |
| ENG | Spatial thinking and engineering | Build, balance, design, represent, revise |
| CRE | Creativity and artistic expression | Imagine, draw, make, music, rhythm, movement, storytelling |
| EXE | Executive function and self-regulation | Working toward a goal, shifting, waiting, planning, emotion naming and co-regulation |

Cross-cutting strands:
- Reading and comprehension.
- Music and rhythm.
- Physical development and motor skills.
- Social-emotional learning.
- Strategy and computational thinking (age appropriate).
- Practical life skills.
- Environmental awareness.
- Indian languages and cultural context.
- Innovator capstone projects.

## 4. Age-band design

### 2–3: Exploration
Prioritise caregiver interaction, sensory exploration, movement, everyday language, object permanence and simple matching. Activities should be brief, safe, tactile and supervised. Avoid choking-size materials and screen-led instruction.

### 3–4: Discovery
Build curiosity, naming, sorting, matching, simple counting experiences, pretend play, story conversation, observation and turn-taking. Use concrete materials and open-ended play.

### 4–5: Foundation
Develop phonological awareness, vocabulary, story retelling, number sense, classification, patterning, simple puzzles, creative construction and early scientific observation. Do not equate readiness with compulsory reading or writing.

### 5–6: School readiness
Develop early literacy and numeracy, communication, sequencing, reasoning, self-regulation, project completion and independent attempts. Include practical life and social learning. Academic alignment should be reviewed by qualified educators.

## 5. Learning progression model

Use competency-level progression, not one overall child score:

1. Introduced — the child has encountered the idea or activity.
2. Developing — emerging attempts or inconsistent demonstration.
3. Demonstrated with support — demonstrates with prompts, modelling or assistance.
4. Demonstrated independently — demonstrates in a familiar context without help.
5. Applied in a new context — transfers the skill to a different activity or setting.

Additional state: **Not yet observed**. This is not a deficit state.

Promotion rules:
- Never promote based only on activity completion.
- Require at least two dated evidence observations across more than one occasion before marking “demonstrated independently”.
- “Applied in a new context” requires an evidence record showing transfer to a different context.
- Parent observation is useful evidence but is not a standardised test.
- Allow educator review and parent correction.
- Avoid ranking children against peers.

## 6. 48-week / 12-month structure

Retain the existing 48-week concept. Organise it as four 12-week quarters:
- Q1 Discover: exposure, relationships, foundational experiences.
- Q2 Explore: practise and connect ideas.
- Q3 Experiment: test, compare, explain and revise.
- Q4 Create: integrate capabilities through projects.

Within each age cohort:
- 12 monthly themes or theme clusters.
- 48 weekly learning intentions.
- A flexible weekly rhythm, not a mandatory daily workload.
- Five suggested experiences per week as a planning ceiling, not a compliance target.
- At least one integrated project per quarter.
- Monthly parent reflection.
- Quarterly portfolio review.

## 7. Curriculum content object — required fields

Every canonical activity must include:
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
- `setting` (indoor/outdoor/either)
- `screenRequirement` (none/optional/required)
- `safetyNotes`
- `supervisionLevel`
- `accessibilityAdaptations`
- `easierVariation`
- `challengeVariation`
- `observableEvidence`
- `parentReflectionPrompt`
- `contentStatus` (draft/review/approved/published/retired)
- `reviewerId`
- `reviewedAt`
- `version`
- `sourceNotes`

## 8. Activity design quality bar

Each activity must:
- Have one clear primary learning objective.
- Be genuinely suitable for its age cohort.
- Use affordable, commonly available materials where possible.
- Explain exactly what the adult does and what the child can do.
- Provide an open-ended question or conversation prompt.
- Include an easier adaptation and a challenge adaptation.
- Identify observable evidence, not inferred intelligence.
- Include safety and supervision notes.
- Be inclusive of different communication, sensory and motor needs.
- Avoid unsafe experiments, choking hazards, toxic materials, sharp tools, flames and unsupervised water access.

## 9. Integrated project example

**Project:** Build a bridge for toy animals (adapt only for age-appropriate, non-choking materials).

Pillars:
- Mathematical thinking: compare lengths and count supports.
- Scientific thinking: observe what happens when load changes.
- Spatial/engineering: design, build and revise.
- Language: describe the design and explain choices.
- Executive function: plan, try, adapt and finish.

Assessment evidence:
- Child's own design choices.
- Attempts to solve a stability problem.
- Description or gesture showing what changed.
- Application of the idea in a second construction.

## 10. Academic mapping

Create an editable curriculum crosswalk to relevant Indian curriculum frameworks only after qualified review. Store:
- Framework name and version.
- Learning outcome identifier.
- Official source URL.
- Mapping rationale.
- Reviewer and review date.
- Confidence / review status.

Never infer that mapping equals accreditation, school recognition or eligibility for a qualification.


---

# SOURCE FILE: `specs/03_ANDROID_UX_AND_DESIGN.md`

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


---

# SOURCE FILE: `specs/04_DATA_AND_TECHNICAL_ARCHITECTURE.md`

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