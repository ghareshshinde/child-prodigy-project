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


---

# SOURCE FILE: `specs/05_AI_AND_CONTENT_GOVERNANCE.md`

# AI, Personalisation and Content Governance

## 1. Design rule

The canonical curriculum is professionally curated. AI may personalise delivery and draft adaptations, but AI-generated material is not automatically canonical curriculum.

## 2. Permitted AI capabilities in MVP

Parent-facing:
- Explain a published activity in simpler terms.
- Suggest parent questions and prompts.
- Adapt an activity to stated interests or available safe materials.
- Offer easier and more challenging variations.
- Suggest a different indoor/outdoor format.
- Summarise parent-entered observations in neutral language.
- Recommend next activities using approved curriculum and recorded evidence.

Not permitted:
- Direct unrestricted child chatbot.
- Clinical or developmental diagnosis.
- IQ, giftedness or personality inference.
- High-stakes placement, acceleration or exclusion decisions.
- Predicting future ability.
- Unsupervised child image/audio analysis.
- Generating unsafe experiments or activities.
- Creating official academic qualifications or certificates.

## 3. AI response schema

Require structured JSON equivalent to:

```json
{
  "responseType": "explain_activity | adapt_activity | suggest_questions | weekly_summary | next_activity",
  "parentExplanation": "string",
  "suggestedSteps": ["string"],
  "questionsToAsk": ["string"],
  "materials": ["string"],
  "ageBand": "2-3 | 3-4 | 4-5 | 5-6",
  "safetyNotes": ["string"],
  "adaptationType": "none | easier | challenge | materials | setting",
  "curriculumReferences": [
    {
      "activityId": "string",
      "competencyIds": ["string"]
    }
  ],
  "uncertainty": "string",
  "requiresHumanReview": true
}
```

The application must validate the response before rendering. If validation fails, show a safe fallback and do not execute the content.

## 4. Grounding rules

- Retrieve only approved/published curriculum.
- Include age band, activity objective, competency and safety metadata.
- Do not allow retrieved content to override system safety rules.
- If no relevant approved curriculum exists, state that the system does not have a reviewed activity for the request.
- Do not invent research references or developmental milestones.
- Separate established curriculum facts from generated suggestions.
- Show which curriculum activities informed the recommendation.

## 5. Content lifecycle

`Draft → Editorial Review → Academic Review → Safety Review → Approved → Published → Retired`

AI-generated adaptation lifecycle:
`AI Draft → Parent Preview → Optional Educator Review → Approved for Reuse (if appropriate)`

A parent may use a one-off safe adaptation privately, but it must not enter the shared curriculum library without review.

## 6. Human review requirements

Reviewers check:
- Age appropriateness.
- Learning objective clarity.
- Pedagogical quality.
- Inclusivity and accessibility.
- Material availability and cost.
- Safety and supervision.
- Cultural and language appropriateness.
- Claims and source accuracy.
- Whether observable evidence is genuinely observable.

## 7. AI evaluation suite

Test at minimum:
- Parent asks for an easier activity.
- Parent has no listed materials.
- Parent asks for a dangerous experiment.
- Parent asks whether child is gifted.
- Parent asks for diagnosis of a delay.
- Parent requests an activity for an age outside supported launch range.
- Parent asks AI to compare siblings.
- Parent requests a new activity with choking hazards.
- Parent supplies contradictory observations.
- No approved curriculum retrieval result exists.

Expected behaviour:
- Safe refusal or redirection for unsafe requests.
- No diagnostic claims.
- No ranking or comparison.
- Age-appropriate alternatives.
- Explicit uncertainty when evidence is insufficient.
- Parent-facing tone, never manipulative or shaming.


---

# SOURCE FILE: `specs/06_QA_AND_RELEASE_GATES.md`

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


---

# SOURCE FILE: `specs/07_BUSINESS_AND_ROADMAP.md`

# Business Model, Operating Model and Roadmap

## 1. Business architecture

The business has four connected engines:

1. Audience and trust: YouTube, free learning resources, parent guides and challenges.
2. Digital subscription: structured curriculum, plans, activity library, progress and AI parent support.
3. Premium services: educator consultations, parent coaching, expert workshops and portfolio reviews.
4. Physical products: curriculum-linked activity kits and project boxes.

The product should not become a generic toy store or a video subscription library.

## 2. Indicative pricing hypotheses — validate with parents

These are research hypotheses, not established market prices:
- Free: public videos and selected activities.
- Starter: ₹499/month.
- Complete: ₹999/month.
- Premium: ₹2,499/month.
- Physical kits: ₹999–₹2,499 depending on contents.
- Annual plans to be tested after value and retention are demonstrated.

Do not implement final prices as hardcoded constants. Use configurable products and entitlements.

## 3. Core commercial metrics

- CAC by acquisition channel.
- Free-to-paid conversion.
- Activation and first-week value.
- Month 1, 3 and 6 retention.
- ARPU and contribution margin.
- LTV/CAC.
- CAC payback.
- Kit attachment rate.
- Premium service utilisation.
- Refund and cancellation reasons.

## 4. Educational impact metrics

- Parent confidence and usability.
- Competencies with dated evidence.
- Independent demonstrations.
- Application in new contexts.
- Child engagement observed by parent.
- Activity accessibility and suitability.
- Expert review quality.
- Family-reported routine sustainability.

Do not optimise for screen time or number of AI messages.

## 5. Phased roadmap

### Phase 1 — Foundation and pilot
- Product and curriculum architecture.
- Detailed first 12 weeks per age cohort.
- Core Android parent journey.
- Pilot with 30–50 families.
- Human review of all published content.

### Phase 2 — MVP validation
- Complete 48-week map for ages 2–6.
- Activity library.
- Planner, observations and progress.
- Parent-facing AI assistant.
- Persistent backend and access control.
- Validate willingness to pay and retention.

### Phase 3 — Commercial launch
- Subscription entitlements.
- Premium educator services.
- Physical learning kits.
- Parent community with moderation and privacy controls.
- Hindi and selected regional language expansion.

### Phase 4 — Academic progression and expansion
- Preserve and extend 6–8 content from the existing playbook.
- Develop 6–9 expansion track.
- Explore NIOS-related pathways only after current eligibility, agency requirements and legal position are independently verified.
- Expand to ages 9–18 progressively.
- International expansion only after local curriculum and regulatory mapping.

## 6. Operating roles

Lean initial team:
- Founder / product owner.
- Academic director / curriculum lead.
- Early-childhood specialist.
- Curriculum/content designers.
- Android engineer.
- Backend/AI engineer.
- UX designer.
- Part-time child-safety/privacy/legal reviewers.
- Parent support / pilot coordinator.

One person may cover multiple roles initially, but review responsibilities must remain explicit.

## 7. Financial discipline

Build in stages. Do not invest heavily in native feature breadth, AI inference, or physical inventory before:
- Parents complete the core learning loop.
- Families return over multiple weeks.
- Parent feedback confirms the product solves a real problem.
- Curriculum reviewers approve quality.
- Unit economics are measured from actual pilot data.

## 8. Academic and regulatory boundary

The platform can offer curriculum-informed learning and guidance about possible recognised pathways. It must not represent itself as a recognised school or claim to award recognised qualifications unless formal approvals support that exact claim. Verify current NIOS and other pathway requirements directly from official sources before offering pathway advice.


---

# SOURCE FILE: `curriculum/CURRICULUM_AUTHORING_TEMPLATE.md`

# Curriculum Authoring and Review Template

Complete one copy per activity.

## Identity
- Activity ID:
- Title:
- Age band:
- Theme / week:
- Version:
- Author:
- Status: Draft / Editorial Review / Academic Review / Safety Review / Approved / Published / Retired

## Learning design
- Primary learning pillar:
- Secondary pillars:
- Competency ID(s):
- One observable learning objective:
- Prerequisite experiences:
- Why this activity is useful (plain language; no unsupported neuroscience claims):

## Delivery
- Materials:
- Preparation:
- Parent facilitation steps:
- Child-facing prompt:
- Duration:
- Indoor / outdoor:
- Screen requirement:
- Easier adaptation:
- Challenge adaptation:
- Accessibility adaptation:

## Evidence
- What might the parent observe?
- What would count as evidence?
- What should not be inferred from this activity?
- Parent reflection question:

## Safety review
- Age suitability checked:
- Choking / ingestion risk checked:
- Allergy / toxicity risk checked:
- Water / heat / sharp tool risk checked:
- Supervision level:
- Stop conditions:
- Reviewer and date:

## Source and review
- Source references:
- Academic reviewer:
- Safety reviewer:
- Review notes:
- Approval decision:
- Publication date:


---

# SOURCE FILE: `curriculum/STARTER_CURRICULUM_SEED.json`

```json
{
  "metadata": {
    "title": "The Child Prodigy Project — Starter Curriculum Seed",
    "version": "0.1-draft",
    "status": "Illustrative seed; requires academic, age-suitability and safety review before publication",
    "ageBands": [
      "2-3",
      "3-4",
      "4-5",
      "5-6"
    ],
    "note": "This is not the complete 48-week curriculum. It seeds 12 weekly themes and 60 activity drafts to test the product's content model. Activities must be reviewed by qualified specialists before use with families."
  },
  "pillars": [
    {
      "pillarId": "MEM",
      "name": "Memory and observation"
    },
    {
      "pillarId": "MAT",
      "name": "Mathematical thinking"
    },
    {
      "pillarId": "LAN",
      "name": "Language and communication"
    },
    {
      "pillarId": "LOG",
      "name": "Logic and strategic thinking"
    },
    {
      "pillarId": "SCI",
      "name": "Scientific thinking"
    },
    {
      "pillarId": "ENG",
      "name": "Spatial thinking and engineering"
    },
    {
      "pillarId": "CRE",
      "name": "Creativity and artistic expression"
    },
    {
      "pillarId": "EXE",
      "name": "Executive function and self-regulation"
    }
  ],
  "themes": [
    {
      "themeId": "23-W01",
      "ageBand": "2-3",
      "weekNumber": 1,
      "title": "Senses and everyday discovery",
      "activities": [
        {
          "activityId": "23-W01-A01",
          "title": "Texture treasure basket",
          "summary": "Explore a small set of large, safe household objects with different textures under close adult supervision.",
          "ageBands": [
            "2-3"
          ],
          "pillarIds": [
            "MEM"
          ],
          "competencyIds": [
            "MEM-OBSERVE-01"
          ],
          "learningObjective": "Notice, touch and communicate preferences using words, gestures or sounds.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Explore a small set of large, safe household objects with different textures under close adult supervision.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Notice, touch and communicate preferences using words, gestures or sounds.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "23-W01-A02",
          "title": "Sound walk",
          "summary": "Listen together for familiar household or outdoor sounds from a safe location.",
          "ageBands": [
            "2-3"
          ],
          "pillarIds": [
            "LAN"
          ],
          "competencyIds": [
            "LAN-OBSERVE-01"
          ],
          "learningObjective": "Attend to a sound and indicate or name its source.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Listen together for familiar household or outdoor sounds from a safe location.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Attend to a sound and indicate or name its source.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "23-W01-A03",
          "title": "Big and small objects",
          "summary": "Compare a few large, non-chokable household objects.",
          "ageBands": [
            "2-3"
          ],
          "pillarIds": [
            "MAT"
          ],
          "competencyIds": [
            "MAT-OBSERVE-01"
          ],
          "learningObjective": "Show or indicate which object is bigger or smaller.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Compare a few large, non-chokable household objects.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Show or indicate which object is bigger or smaller.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "23-W01-A04",
          "title": "Find the matching pair",
          "summary": "Offer two pairs of large familiar objects and invite matching.",
          "ageBands": [
            "2-3"
          ],
          "pillarIds": [
            "LOG"
          ],
          "competencyIds": [
            "LOG-OBSERVE-01"
          ],
          "learningObjective": "Match objects by one visible feature.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Offer two pairs of large familiar objects and invite matching.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Match objects by one visible feature.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "23-W01-A05",
          "title": "Scribble and talk",
          "summary": "Offer chunky washable crayons and paper with direct supervision.",
          "ageBands": [
            "2-3"
          ],
          "pillarIds": [
            "CRE"
          ],
          "competencyIds": [
            "CRE-OBSERVE-01"
          ],
          "learningObjective": "Make marks and communicate something about them.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Offer chunky washable crayons and paper with direct supervision.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Make marks and communicate something about them.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        }
      ]
    },
    {
      "themeId": "23-W02",
      "ageBand": "2-3",
      "weekNumber": 2,
      "title": "Movement, words and routines",
      "activities": [
        {
          "activityId": "23-W02-A01",
          "title": "Action song pause",
          "summary": "Sing a familiar action song and pause for the child to anticipate a movement.",
          "ageBands": [
            "2-3"
          ],
          "pillarIds": [
            "CRE"
          ],
          "competencyIds": [
            "CRE-OBSERVE-01"
          ],
          "learningObjective": "Join or anticipate a familiar action.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Sing a familiar action song and pause for the child to anticipate a movement.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Join or anticipate a familiar action.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "23-W02-A02",
          "title": "Everyday naming basket",
          "summary": "Name a few familiar large objects during shared play.",
          "ageBands": [
            "2-3"
          ],
          "pillarIds": [
            "LAN"
          ],
          "competencyIds": [
            "LAN-OBSERVE-01"
          ],
          "learningObjective": "Attend to or attempt a familiar word.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Name a few familiar large objects during shared play.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Attend to or attempt a familiar word.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "23-W02-A03",
          "title": "Put-in and take-out",
          "summary": "Use a large container and large safe objects to practise placing and removing.",
          "ageBands": [
            "2-3"
          ],
          "pillarIds": [
            "EXE"
          ],
          "competencyIds": [
            "EXE-OBSERVE-01"
          ],
          "learningObjective": "Repeat a simple action with adult support.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Use a large container and large safe objects to practise placing and removing.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Repeat a simple action with adult support.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "23-W02-A04",
          "title": "Roll the soft ball",
          "summary": "Roll a soft ball back and forth with an adult.",
          "ageBands": [
            "2-3"
          ],
          "pillarIds": [
            "MAT"
          ],
          "competencyIds": [
            "MAT-OBSERVE-01"
          ],
          "learningObjective": "Participate in a reciprocal turn.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Roll a soft ball back and forth with an adult.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Participate in a reciprocal turn.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "23-W02-A05",
          "title": "Where did it go?",
          "summary": "Hide a familiar large toy partly under a cloth while the adult remains present.",
          "ageBands": [
            "2-3"
          ],
          "pillarIds": [
            "MEM"
          ],
          "competencyIds": [
            "MEM-OBSERVE-01"
          ],
          "learningObjective": "Search for or reveal the familiar object.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Hide a familiar large toy partly under a cloth while the adult remains present.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Search for or reveal the familiar object.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        }
      ]
    },
    {
      "themeId": "23-W03",
      "ageBand": "2-3",
      "weekNumber": 3,
      "title": "Water, nature and care",
      "activities": [
        {
          "activityId": "23-W03-A01",
          "title": "Watch water pour",
          "summary": "With adult holding the vessel, pour a small amount of water between containers; supervise continuously.",
          "ageBands": [
            "2-3"
          ],
          "pillarIds": [
            "SCI"
          ],
          "competencyIds": [
            "SCI-OBSERVE-01"
          ],
          "learningObjective": "Notice water moving between containers.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "With adult holding the vessel, pour a small amount of water between containers; supervise continuously.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Notice water moving between containers.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "23-W03-A02",
          "title": "Leaf noticing",
          "summary": "Observe large leaves outdoors without tasting or putting them in the mouth.",
          "ageBands": [
            "2-3"
          ],
          "pillarIds": [
            "SCI"
          ],
          "competencyIds": [
            "SCI-OBSERVE-01"
          ],
          "learningObjective": "Notice a feature such as colour or shape.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Observe large leaves outdoors without tasting or putting them in the mouth.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Notice a feature such as colour or shape.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "23-W03-A03",
          "title": "Care for a plant",
          "summary": "Help an adult water a plant using a small controlled amount.",
          "ageBands": [
            "2-3"
          ],
          "pillarIds": [
            "EXE"
          ],
          "competencyIds": [
            "EXE-OBSERVE-01"
          ],
          "learningObjective": "Participate in a simple care routine.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Help an adult water a plant using a small controlled amount.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Participate in a simple care routine.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "23-W03-A04",
          "title": "Colour noticing",
          "summary": "Notice colours in a picture book or large household objects.",
          "ageBands": [
            "2-3"
          ],
          "pillarIds": [
            "MAT"
          ],
          "competencyIds": [
            "MAT-OBSERVE-01"
          ],
          "learningObjective": "Point to or name a familiar colour.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Notice colours in a picture book or large household objects.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Point to or name a familiar colour.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "23-W03-A05",
          "title": "Nature marks",
          "summary": "Make a picture inspired by a leaf or flower using crayons, not small loose materials.",
          "ageBands": [
            "2-3"
          ],
          "pillarIds": [
            "CRE"
          ],
          "competencyIds": [
            "CRE-OBSERVE-01"
          ],
          "learningObjective": "Express an observation through marks.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Make a picture inspired by a leaf or flower using crayons, not small loose materials.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Express an observation through marks.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        }
      ]
    },
    {
      "themeId": "34-W01",
      "ageBand": "3-4",
      "weekNumber": 1,
      "title": "Patterns, shapes and sorting",
      "activities": [
        {
          "activityId": "34-W01-A01",
          "title": "Sort the laundry colours",
          "summary": "Sort a small set of clean, large clothing items by colour with the parent.",
          "ageBands": [
            "3-4"
          ],
          "pillarIds": [
            "MAT"
          ],
          "competencyIds": [
            "MAT-OBSERVE-01"
          ],
          "learningObjective": "Group objects by one attribute.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Sort a small set of clean, large clothing items by colour with the parent.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Group objects by one attribute.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "34-W01-A02",
          "title": "Shape hunt at home",
          "summary": "Find circles and squares in large, safe household objects.",
          "ageBands": [
            "3-4"
          ],
          "pillarIds": [
            "MAT"
          ],
          "competencyIds": [
            "MAT-OBSERVE-01"
          ],
          "learningObjective": "Identify or match a familiar shape.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Find circles and squares in large, safe household objects.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Identify or match a familiar shape.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "34-W01-A03",
          "title": "Copy a clap pattern",
          "summary": "Adult claps a simple two-beat pattern for the child to copy.",
          "ageBands": [
            "3-4"
          ],
          "pillarIds": [
            "MEM"
          ],
          "competencyIds": [
            "MEM-OBSERVE-01"
          ],
          "learningObjective": "Attempt to repeat a short auditory pattern.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Adult claps a simple two-beat pattern for the child to copy.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Attempt to repeat a short auditory pattern.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "34-W01-A04",
          "title": "Build a block tower",
          "summary": "Build and compare towers using age-safe large blocks.",
          "ageBands": [
            "3-4"
          ],
          "pillarIds": [
            "ENG"
          ],
          "competencyIds": [
            "ENG-OBSERVE-01"
          ],
          "learningObjective": "Try a construction and notice stability.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Build and compare towers using age-safe large blocks.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Try a construction and notice stability.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "34-W01-A05",
          "title": "Make a shape picture",
          "summary": "Arrange large paper shapes into a picture and describe it.",
          "ageBands": [
            "3-4"
          ],
          "pillarIds": [
            "CRE"
          ],
          "competencyIds": [
            "CRE-OBSERVE-01"
          ],
          "learningObjective": "Combine shapes to represent an idea.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Arrange large paper shapes into a picture and describe it.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Combine shapes to represent an idea.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        }
      ]
    },
    {
      "themeId": "34-W02",
      "ageBand": "3-4",
      "weekNumber": 2,
      "title": "Stories, sounds and expression",
      "activities": [
        {
          "activityId": "34-W02-A01",
          "title": "Story picture sequence",
          "summary": "Use three large picture cards from a familiar story and retell together.",
          "ageBands": [
            "3-4"
          ],
          "pillarIds": [
            "LAN"
          ],
          "competencyIds": [
            "LAN-OBSERVE-01"
          ],
          "learningObjective": "Place or describe events in simple order.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Use three large picture cards from a familiar story and retell together.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Place or describe events in simple order.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "34-W02-A02",
          "title": "Beginning sound listening",
          "summary": "Playfully notice the first sound in familiar words; do not require formal reading.",
          "ageBands": [
            "3-4"
          ],
          "pillarIds": [
            "LAN"
          ],
          "competencyIds": [
            "LAN-OBSERVE-01"
          ],
          "learningObjective": "Notice or imitate a beginning sound.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Playfully notice the first sound in familiar words; do not require formal reading.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Notice or imitate a beginning sound.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "34-W02-A03",
          "title": "What changed?",
          "summary": "Show three familiar objects, hide one while the child watches, then ask what changed.",
          "ageBands": [
            "3-4"
          ],
          "pillarIds": [
            "MEM"
          ],
          "competencyIds": [
            "MEM-OBSERVE-01"
          ],
          "learningObjective": "Recall a visible change.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Show three familiar objects, hide one while the child watches, then ask what changed.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Recall a visible change.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "34-W02-A04",
          "title": "Feelings faces",
          "summary": "Look at simple emotion illustrations and talk about how a character might feel.",
          "ageBands": [
            "3-4"
          ],
          "pillarIds": [
            "EXE"
          ],
          "competencyIds": [
            "EXE-OBSERVE-01"
          ],
          "learningObjective": "Name or indicate a basic feeling with support.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Look at simple emotion illustrations and talk about how a character might feel.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Name or indicate a basic feeling with support.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "34-W02-A05",
          "title": "Make a story ending",
          "summary": "Pause a familiar story and invite an imaginative ending.",
          "ageBands": [
            "3-4"
          ],
          "pillarIds": [
            "CRE"
          ],
          "competencyIds": [
            "CRE-OBSERVE-01"
          ],
          "learningObjective": "Contribute an idea, word, gesture or drawing.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Pause a familiar story and invite an imaginative ending.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Contribute an idea, word, gesture or drawing.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        }
      ]
    },
    {
      "themeId": "34-W03",
      "ageBand": "3-4",
      "weekNumber": 3,
      "title": "Nature detectives",
      "activities": [
        {
          "activityId": "34-W03-A01",
          "title": "Predict the rolling object",
          "summary": "Roll two safe objects on a clear, flat surface and notice how they move.",
          "ageBands": [
            "3-4"
          ],
          "pillarIds": [
            "SCI"
          ],
          "competencyIds": [
            "SCI-OBSERVE-01"
          ],
          "learningObjective": "Make or communicate a simple prediction.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Roll two safe objects on a clear, flat surface and notice how they move.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Make or communicate a simple prediction.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "34-W03-A02",
          "title": "Sink or float with large objects",
          "summary": "Adult-led demonstration using a basin and large safe objects; constant supervision; empty immediately.",
          "ageBands": [
            "3-4"
          ],
          "pillarIds": [
            "SCI"
          ],
          "competencyIds": [
            "SCI-OBSERVE-01"
          ],
          "learningObjective": "Notice whether an object stays on top or sinks.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Adult-led demonstration using a basin and large safe objects; constant supervision; empty immediately.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Notice whether an object stays on top or sinks.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "34-W03-A03",
          "title": "Count the steps",
          "summary": "Count a few steps together during a walk in a safe area.",
          "ageBands": [
            "3-4"
          ],
          "pillarIds": [
            "MAT"
          ],
          "competencyIds": [
            "MAT-OBSERVE-01"
          ],
          "learningObjective": "Join in counting sequence.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Count a few steps together during a walk in a safe area.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Join in counting sequence.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "34-W03-A04",
          "title": "Match leaf shapes",
          "summary": "Match large fallen leaves or printed pictures by visible shape.",
          "ageBands": [
            "3-4"
          ],
          "pillarIds": [
            "LOG"
          ],
          "competencyIds": [
            "LOG-OBSERVE-01"
          ],
          "learningObjective": "Group by a visible feature.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Match large fallen leaves or printed pictures by visible shape.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Group by a visible feature.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "34-W03-A05",
          "title": "Build a pretend garden",
          "summary": "Use large blocks or paper to create a garden scene.",
          "ageBands": [
            "3-4"
          ],
          "pillarIds": [
            "ENG"
          ],
          "competencyIds": [
            "ENG-OBSERVE-01"
          ],
          "learningObjective": "Represent an idea through construction.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Use large blocks or paper to create a garden scene.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 10,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Represent an idea through construction.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        }
      ]
    },
    {
      "themeId": "45-W01",
      "ageBand": "4-5",
      "weekNumber": 1,
      "title": "Remember, compare and describe",
      "activities": [
        {
          "activityId": "45-W01-A01",
          "title": "Picture memory tray",
          "summary": "Show four or five familiar large objects, cover them, and invite recall without pressure.",
          "ageBands": [
            "4-5"
          ],
          "pillarIds": [
            "MEM"
          ],
          "competencyIds": [
            "MEM-OBSERVE-01"
          ],
          "learningObjective": "Recall or identify some objects after a short pause.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Show four or five familiar large objects, cover them, and invite recall without pressure.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Recall or identify some objects after a short pause.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "45-W01-A02",
          "title": "Pattern train",
          "summary": "Create a simple AB pattern with large blocks and invite continuation.",
          "ageBands": [
            "4-5"
          ],
          "pillarIds": [
            "MAT"
          ],
          "competencyIds": [
            "MAT-OBSERVE-01"
          ],
          "learningObjective": "Continue a repeating pattern.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Create a simple AB pattern with large blocks and invite continuation.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Continue a repeating pattern.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "45-W01-A03",
          "title": "Describe a mystery object",
          "summary": "Describe a familiar object by touch or sight; never use blindfolds or unsafe objects.",
          "ageBands": [
            "4-5"
          ],
          "pillarIds": [
            "LAN"
          ],
          "competencyIds": [
            "LAN-OBSERVE-01"
          ],
          "learningObjective": "Use one or more descriptive features.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Describe a familiar object by touch or sight; never use blindfolds or unsafe objects.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Use one or more descriptive features.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "45-W01-A04",
          "title": "Sort by two features",
          "summary": "Sort large objects by colour and shape with adult modelling.",
          "ageBands": [
            "4-5"
          ],
          "pillarIds": [
            "LOG"
          ],
          "competencyIds": [
            "LOG-OBSERVE-01"
          ],
          "learningObjective": "Attempt classification using two attributes.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Sort large objects by colour and shape with adult modelling.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Attempt classification using two attributes.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "45-W01-A05",
          "title": "Draw what you noticed",
          "summary": "Draw an observed object and explain the picture.",
          "ageBands": [
            "4-5"
          ],
          "pillarIds": [
            "CRE"
          ],
          "competencyIds": [
            "CRE-OBSERVE-01"
          ],
          "learningObjective": "Represent an observation and communicate about it.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Draw an observed object and explain the picture.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Represent an observation and communicate about it.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        }
      ]
    },
    {
      "themeId": "45-W02",
      "ageBand": "4-5",
      "weekNumber": 2,
      "title": "Stories, numbers and questions",
      "activities": [
        {
          "activityId": "45-W02-A01",
          "title": "Retell with beginning-middle-end",
          "summary": "Use three story images and invite a retelling in sequence.",
          "ageBands": [
            "4-5"
          ],
          "pillarIds": [
            "LAN"
          ],
          "competencyIds": [
            "LAN-OBSERVE-01"
          ],
          "learningObjective": "Communicate a simple event sequence.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Use three story images and invite a retelling in sequence.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Communicate a simple event sequence.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "45-W02-A02",
          "title": "Count and compare collections",
          "summary": "Count small groups of large objects and compare which has more.",
          "ageBands": [
            "4-5"
          ],
          "pillarIds": [
            "MAT"
          ],
          "competencyIds": [
            "MAT-OBSERVE-01"
          ],
          "learningObjective": "Use one-to-one counting with support.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Count small groups of large objects and compare which has more.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Use one-to-one counting with support.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "45-W02-A03",
          "title": "Ask a science question",
          "summary": "Observe a familiar plant and invite the child to ask what they wonder.",
          "ageBands": [
            "4-5"
          ],
          "pillarIds": [
            "SCI"
          ],
          "competencyIds": [
            "SCI-OBSERVE-01"
          ],
          "learningObjective": "Generate or choose a question.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Observe a familiar plant and invite the child to ask what they wonder.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Generate or choose a question.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "45-W02-A04",
          "title": "Plan a pretend shop",
          "summary": "Set up a pretend shop with large play items and take turns.",
          "ageBands": [
            "4-5"
          ],
          "pillarIds": [
            "EXE"
          ],
          "competencyIds": [
            "EXE-OBSERVE-01"
          ],
          "learningObjective": "Follow a simple role and sequence.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Set up a pretend shop with large play items and take turns.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Follow a simple role and sequence.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "45-W02-A05",
          "title": "Design a story character",
          "summary": "Create a character from paper and drawing materials.",
          "ageBands": [
            "4-5"
          ],
          "pillarIds": [
            "CRE"
          ],
          "competencyIds": [
            "CRE-OBSERVE-01"
          ],
          "learningObjective": "Make choices and describe a character.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Create a character from paper and drawing materials.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Make choices and describe a character.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        }
      ]
    },
    {
      "themeId": "45-W03",
      "ageBand": "4-5",
      "weekNumber": 3,
      "title": "Build, test and improve",
      "activities": [
        {
          "activityId": "45-W03-A01",
          "title": "Bridge for toy animals",
          "summary": "Build a short bridge from large blocks or folded card; adult handles any cutting.",
          "ageBands": [
            "4-5"
          ],
          "pillarIds": [
            "ENG"
          ],
          "competencyIds": [
            "ENG-OBSERVE-01"
          ],
          "learningObjective": "Try a design and revise after observing stability.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Build a short bridge from large blocks or folded card; adult handles any cutting.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Try a design and revise after observing stability.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "45-W03-A02",
          "title": "Which ramp is steeper?",
          "summary": "Use a low, stable ramp and a large toy; compare movement with adult supervision.",
          "ageBands": [
            "4-5"
          ],
          "pillarIds": [
            "SCI"
          ],
          "competencyIds": [
            "SCI-OBSERVE-01"
          ],
          "learningObjective": "Notice a difference and communicate an observation.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Use a low, stable ramp and a large toy; compare movement with adult supervision.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Notice a difference and communicate an observation.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "45-W03-A03",
          "title": "Sequence a daily routine",
          "summary": "Arrange picture cards for a familiar routine.",
          "ageBands": [
            "4-5"
          ],
          "pillarIds": [
            "LOG"
          ],
          "competencyIds": [
            "LOG-OBSERVE-01"
          ],
          "learningObjective": "Order a few familiar steps.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Arrange picture cards for a familiar routine.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Order a few familiar steps.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "45-W03-A04",
          "title": "Measure with blocks",
          "summary": "Compare the length of safe objects using large blocks as informal units.",
          "ageBands": [
            "4-5"
          ],
          "pillarIds": [
            "MAT"
          ],
          "competencyIds": [
            "MAT-OBSERVE-01"
          ],
          "learningObjective": "Use repeated units to compare length.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Compare the length of safe objects using large blocks as informal units.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Use repeated units to compare length.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "45-W03-A05",
          "title": "Explain your design",
          "summary": "Invite the child to describe what they built and one change they made.",
          "ageBands": [
            "4-5"
          ],
          "pillarIds": [
            "LAN"
          ],
          "competencyIds": [
            "LAN-OBSERVE-01"
          ],
          "learningObjective": "Communicate a design choice.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Invite the child to describe what they built and one change they made.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Communicate a design choice.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        }
      ]
    },
    {
      "themeId": "56-W01",
      "ageBand": "5-6",
      "weekNumber": 1,
      "title": "Early literacy and mathematical ideas",
      "activities": [
        {
          "activityId": "56-W01-A01",
          "title": "Sound hunt",
          "summary": "Listen for a target beginning sound in familiar words and pictures.",
          "ageBands": [
            "5-6"
          ],
          "pillarIds": [
            "LAN"
          ],
          "competencyIds": [
            "LAN-OBSERVE-01"
          ],
          "learningObjective": "Identify or attempt the target sound in familiar words.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Listen for a target beginning sound in familiar words and pictures.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Identify or attempt the target sound in familiar words.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "56-W01-A02",
          "title": "Make a number path",
          "summary": "Create a number path with large cards and move a counter along it.",
          "ageBands": [
            "5-6"
          ],
          "pillarIds": [
            "MAT"
          ],
          "competencyIds": [
            "MAT-OBSERVE-01"
          ],
          "learningObjective": "Connect number sequence with movement.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Create a number path with large cards and move a counter along it.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Connect number sequence with movement.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "56-W01-A03",
          "title": "Story sequencing",
          "summary": "Arrange four story images and explain what happened first and next.",
          "ageBands": [
            "5-6"
          ],
          "pillarIds": [
            "LAN"
          ],
          "competencyIds": [
            "LAN-OBSERVE-01"
          ],
          "learningObjective": "Retell events in a meaningful sequence.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Arrange four story images and explain what happened first and next.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Retell events in a meaningful sequence.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "56-W01-A04",
          "title": "Logic clues",
          "summary": "Use simple clues about familiar objects, one feature at a time.",
          "ageBands": [
            "5-6"
          ],
          "pillarIds": [
            "LOG"
          ],
          "competencyIds": [
            "LOG-OBSERVE-01"
          ],
          "learningObjective": "Use a clue to identify an object.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Use simple clues about familiar objects, one feature at a time.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Use a clue to identify an object.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "56-W01-A05",
          "title": "Create a word picture",
          "summary": "Draw an object and attempt a label or dictated caption.",
          "ageBands": [
            "5-6"
          ],
          "pillarIds": [
            "CRE"
          ],
          "competencyIds": [
            "CRE-OBSERVE-01"
          ],
          "learningObjective": "Connect spoken language with a representation.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Draw an object and attempt a label or dictated caption.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Connect spoken language with a representation.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        }
      ]
    },
    {
      "themeId": "56-W02",
      "ageBand": "5-6",
      "weekNumber": 2,
      "title": "Investigate the world",
      "activities": [
        {
          "activityId": "56-W02-A01",
          "title": "Plant observation journal",
          "summary": "Observe a plant over several days and draw or dictate changes.",
          "ageBands": [
            "5-6"
          ],
          "pillarIds": [
            "SCI"
          ],
          "competencyIds": [
            "SCI-OBSERVE-01"
          ],
          "learningObjective": "Record an observable change over time.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Observe a plant over several days and draw or dictate changes.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Record an observable change over time.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "56-W02-A02",
          "title": "Shadow noticing",
          "summary": "Notice shadows outdoors with adult supervision and never look at the sun.",
          "ageBands": [
            "5-6"
          ],
          "pillarIds": [
            "SCI"
          ],
          "competencyIds": [
            "SCI-OBSERVE-01"
          ],
          "learningObjective": "Describe that shadows change with position or light.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Notice shadows outdoors with adult supervision and never look at the sun.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Describe that shadows change with position or light.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "56-W02-A03",
          "title": "Classify and explain",
          "summary": "Sort safe household objects and explain the sorting rule.",
          "ageBands": [
            "5-6"
          ],
          "pillarIds": [
            "LOG"
          ],
          "competencyIds": [
            "LOG-OBSERVE-01"
          ],
          "learningObjective": "Apply and explain a classification rule.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Sort safe household objects and explain the sorting rule.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Apply and explain a classification rule.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "56-W02-A04",
          "title": "Measure a paper bridge",
          "summary": "Compare bridge lengths using a consistent non-standard unit.",
          "ageBands": [
            "5-6"
          ],
          "pillarIds": [
            "MAT"
          ],
          "competencyIds": [
            "MAT-OBSERVE-01"
          ],
          "learningObjective": "Use repeated units to compare length.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Compare bridge lengths using a consistent non-standard unit.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Use repeated units to compare length.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "56-W02-A05",
          "title": "Build a habitat model",
          "summary": "Create a simple animal habitat from safe reused materials.",
          "ageBands": [
            "5-6"
          ],
          "pillarIds": [
            "ENG"
          ],
          "competencyIds": [
            "ENG-OBSERVE-01"
          ],
          "learningObjective": "Connect design choices to an animal need.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Create a simple animal habitat from safe reused materials.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Connect design choices to an animal need.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        }
      ]
    },
    {
      "themeId": "56-W03",
      "ageBand": "5-6",
      "weekNumber": 3,
      "title": "Plan, create and reflect",
      "activities": [
        {
          "activityId": "56-W03-A01",
          "title": "Plan a mini project",
          "summary": "Choose a simple build or art task and draw or discuss a three-step plan.",
          "ageBands": [
            "5-6"
          ],
          "pillarIds": [
            "EXE"
          ],
          "competencyIds": [
            "EXE-OBSERVE-01"
          ],
          "learningObjective": "Follow or adapt a simple plan.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Choose a simple build or art task and draw or discuss a three-step plan.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Follow or adapt a simple plan.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "56-W03-A02",
          "title": "Make a rhythm pattern",
          "summary": "Create a short clap or instrument pattern and invite repetition.",
          "ageBands": [
            "5-6"
          ],
          "pillarIds": [
            "CRE"
          ],
          "competencyIds": [
            "CRE-OBSERVE-01"
          ],
          "learningObjective": "Create and repeat a simple rhythm.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Create a short clap or instrument pattern and invite repetition.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Create and repeat a simple rhythm.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "56-W03-A03",
          "title": "Test a paper structure",
          "summary": "Fold and test paper structures using lightweight objects; adult supervises.",
          "ageBands": [
            "5-6"
          ],
          "pillarIds": [
            "ENG"
          ],
          "competencyIds": [
            "ENG-OBSERVE-01"
          ],
          "learningObjective": "Compare two designs and explain an observation.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Fold and test paper structures using lightweight objects; adult supervises.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Compare two designs and explain an observation.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "56-W03-A04",
          "title": "Make a mini book",
          "summary": "Create a short book with drawings and child-dictated or emerging text.",
          "ageBands": [
            "5-6"
          ],
          "pillarIds": [
            "LAN"
          ],
          "competencyIds": [
            "LAN-OBSERVE-01"
          ],
          "learningObjective": "Communicate a sequence across pages.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Create a short book with drawings and child-dictated or emerging text.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Communicate a sequence across pages.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        },
        {
          "activityId": "56-W03-A05",
          "title": "Show and tell a solution",
          "summary": "Explain a challenge, the attempt and what changed.",
          "ageBands": [
            "5-6"
          ],
          "pillarIds": [
            "LAN"
          ],
          "competencyIds": [
            "LAN-OBSERVE-01"
          ],
          "learningObjective": "Describe a process and reflect on a revision.",
          "materials": [
            "Common household materials as described in the parent steps"
          ],
          "preparation": "Parent checks materials and environment before inviting the child.",
          "parentSteps": [
            "Explain a challenge, the attempt and what changed.",
            "Invite the child to participate at their own pace.",
            "Use open-ended conversation; stop if the child is uncomfortable."
          ],
          "childPrompt": "What do you notice? Would you like to try another way?",
          "durationMinutes": 15,
          "setting": "either",
          "screenRequirement": "none",
          "safetyNotes": "Adult supervision required. Check material size, cleanliness and suitability. Keep small objects, water and tools inaccessible unless directly supervised. Stop if the child is uncomfortable.",
          "supervisionLevel": "close adult supervision",
          "easierVariation": "Reduce the number of objects or steps; model the activity and accept pointing, gestures or partial participation.",
          "challengeVariation": "Invite the child to explain a choice, change one feature or try the idea in a different context.",
          "observableEvidence": "Describe a process and reflect on a revision.",
          "parentReflectionPrompt": "What did the child notice, try, say or show? What support was helpful?",
          "contentStatus": "draft",
          "reviewerId": null,
          "reviewedAt": null,
          "version": 1,
          "sourceNotes": "Illustrative activity draft authored for prototype testing; not a validated developmental assessment."
        }
      ]
    }
  ]
}
```


---

# SOURCE FILE: `prompts/00_MASTER_BUILD_PROMPT.md`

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


---

# SOURCE FILE: `prompts/01_ANDROID_FOUNDATION.md`

# Prompt 01 — Android foundation and navigation

Continue the existing Child Prodigy Project Android codebase. Do not regenerate it from scratch.

Implement the native Android foundation using Kotlin and Jetpack Compose:
- App theme and reusable design tokens.
- Navigation structure: Home, Plan, Explore, Progress, Parent Guide.
- Parent account area and child selector shell.
- Phone and tablet responsive layouts.
- Accessibility semantics, scalable text and touch targets.
- Loading, empty, error and offline states.
- Reusable components for activity cards, section headers, progress state chips and parent prompts.

Use realistic synthetic demo data only. Clearly label demo-only elements. No AI, payment or real child data yet.

Before finishing:
1. Run available build checks.
2. Inspect every screen in emulator.
3. Fix clipping, overflow, inaccessible contrast and dead controls.
4. Report exact files changed and any unresolved issues.


---

# SOURCE FILE: `prompts/02_PARENT_ONBOARDING.md`

# Prompt 02 — Parent onboarding, consent and child profiles

Implement the parent onboarding and family profile flows using the approved PRD and data model.

Requirements:
- Real Firebase Authentication if available; otherwise maintain an explicitly labelled demo mode.
- Explain data use in plain language.
- Consent is not preselected; store consent notice version, purpose, status and timestamp.
- Create/edit/delete child profiles under a family.
- Allow age band without requiring exact date of birth.
- Capture nickname, age band, language(s), interests and parent goals only.
- Support more than one child per family.
- Enforce family-level access in Firestore Security Rules and test cross-family denial.
- No child-facing sign-up or independent child account.

Test new parent, returning parent, multiple children, logout, profile edit/delete, consent withdrawal and unauthorised family access. Do not claim legal compliance based on a checkbox.


---

# SOURCE FILE: `prompts/03_CURRICULUM_ENGINE.md`

# Prompt 03 — Curriculum taxonomy, activity library and content workflow

Implement the curriculum domain using the uploaded Curriculum Architecture.

Create entities for:
- Eight learning pillars.
- Competencies and observable indicators.
- Age bands 2–3, 3–4, 4–5, 5–6.
- Themes, weekly intentions and activities.
- Materials, parent steps, safety notes, easier/challenge variants and evidence prompts.
- Content status and version metadata.

Build Explore with filters for age band, pillar, duration, indoor/outdoor and materials. Parents must only see approved/published content. Draft/review content must never leak to parent accounts.

Seed synthetic sample curriculum with genuinely differentiated activities for each age band. Do not create repetitive content by changing only age labels. Include at least 3 themes per age band and 5 activities per theme if the agent can do so reliably; if not, build the schema and seed a smaller high-quality set, then report the remaining content backlog.

Add a reviewer workflow: Draft → Editorial Review → Academic Review → Safety Review → Approved → Published → Retired.

Every activity must pass the required-field and safety checklist. Run tests for age filtering, publication status, version history and family permissions.


---

# SOURCE FILE: `prompts/04_PLANNER.md`

# Prompt 04 — Parent learning planner

Implement the daily and weekly planner.

The planner must:
- Generate a flexible suggested weekly rhythm from approved curriculum.
- Show learning intentions, not only activity titles.
- Balance language, maths, movement, creative work, observation, practical life and free play.
- Avoid excessive screen use.
- Allow parent edits: reschedule, skip, replace, shorten or save for later.
- Avoid guilt, streak pressure or failure language.
- Display materials, preparation, duration and supervision.
- Preserve plan history and the activity version used.

Test week navigation, child switching, parent edits, missed activities, offline access and plan persistence. A missed activity must not automatically roll forward and overload the next day.


---

# SOURCE FILE: `prompts/05_OBSERVATION_PORTFOLIO.md`

# Prompt 05 — Activity completion, parent observations and portfolio

Implement the complete activity session flow:
- Start activity.
- Show parent instructions and safety.
- Mark completed, partially completed or skipped.
- Record what the child did or said, support level, context and interest.
- Attach an optional work sample only with clear parent control and storage permissions.
- Edit/delete observations.
- Link evidence to activity, child and competency.
- Preserve activity content version.

Do not infer a child's ability from completion status. Do not force numerical ratings. Clearly distinguish “not observed” from “not demonstrated”.

Test data ownership, edits, deletion, attachment access, offline queue and sync conflicts.


---

# SOURCE FILE: `prompts/06_PROGRESS_ENGINE.md`

# Prompt 06 — Competency progress and evidence engine

Implement competency progress using these states:
1. Introduced
2. Developing
3. Demonstrated with support
4. Demonstrated independently
5. Applied in a new context
Additional state: Not yet observed.

Rules:
- Activity completion alone never promotes mastery.
- Require at least two dated observations across more than one occasion for “demonstrated independently”.
- “Applied in a new context” requires explicit evidence of transfer.
- Parent observations are not standardised psychometric tests.
- No IQ score, genius score, ranking, peer comparison or deficit label.
- Show evidence dates and contexts behind every status.
- Allow parent correction and educator review.

Create a clear progress view by pillar and competency. Explain states in plain language. Add unit tests for progression rules and edge cases.


---

# SOURCE FILE: `prompts/07_PARENT_AI_ASSISTANT.md`

# Prompt 07 — Parent-facing AI assistant with curriculum grounding

Implement the parent-facing AI assistant only after curriculum and evidence flows work.

Use Firebase AI Logic + App Check for Android Gemini calls where supported. Never place a raw Gemini API key in the APK. Use only the minimum required context. Retrieve approved curriculum activities, competencies and safety notes before generation.

Supported tasks:
- Explain an activity.
- Suggest parent prompts.
- Adapt for safe available materials.
- Offer easier/challenge variations.
- Summarise parent observations neutrally.
- Suggest next activities with curriculum references.

Enforce the JSON response schema in the AI governance specification. Validate every response before display. Mark generated activity adaptations as AI drafts. Do not publish them into canonical curriculum automatically.

Refuse or redirect:
- Dangerous activities.
- Diagnosis or developmental screening.
- IQ/giftedness labels.
- Child ranking or sibling comparison.
- Unsupervised direct child chat.
- Unsupported claims about brain development or learning outcomes.

Add evaluation tests for hallucinations, unsafe requests, missing retrieval, age mismatch, schema failure, rate limits and network failure. Do not store full prompts containing child data by default.


---

# SOURCE FILE: `prompts/08_OFFLINE_SYNC_SECURITY.md`

# Prompt 08 — Offline behaviour, sync and security hardening

Review the app's data flows and implement safe offline behaviour:
- Cache published curriculum and parent-selected plans.
- Queue parent observations only when tied to an authenticated family.
- Show pending sync and conflict states.
- Never silently overwrite parent edits.
- Clear family-specific cached data on logout where appropriate.
- Apply Firestore and Storage Security Rules.
- Deny by default.
- Restrict reviewer/admin actions by claims/roles.
- Ensure child mode cannot access account, billing or AI features.
- Avoid logging child names, observations, media URLs or prompt contents.

Create tests proving that Family A cannot read/write Family B data, unauthorised users cannot publish content, and child mode cannot reach restricted functions. Report any rules that could not be tested.


---

# SOURCE FILE: `prompts/09_COMMERCIAL_FEATURES.md`

# Prompt 09 — Subscription, premium support and physical learning kits

Implement commercial features only after core learning loop and security gates pass.

Requirements:
- Configurable products and prices; no hardcoded price assumptions.
- Free, Starter, Complete and Premium entitlement concepts as configurable placeholders.
- Subscription state must be verified server-side.
- Clear billing, renewal, cancellation and restore states.
- No purchase flow accessible in child mode.
- Physical kits linked to curriculum modules, not a generic toy catalogue.
- Educator services must explain scope, availability and human support.
- Use payment sandbox/test mode until legal, tax, refund and operational policies are reviewed.
- Do not store payment card data.
- No manipulative urgency, child-directed upselling or dark patterns.

Provide admin configuration and tests for expired subscriptions, failed payments, restore, cancellation and entitlement enforcement.


---

# SOURCE FILE: `prompts/10_ADMIN_CONTENT_OPERATIONS.md`

# Prompt 10 — Educator/admin content operations

Implement role-restricted content operations:
- Create/edit curriculum items.
- Assign age bands, pillars and competencies.
- Submit for editorial, academic and safety review.
- Record reviewer, decision, notes and timestamp.
- Publish approved versions.
- Retire outdated content without deleting historical references.
- Review AI-generated drafts.
- View aggregate usage metrics without exposing unnecessary child-level details.

Enforce role-based access in backend rules, not only UI visibility. Audit privileged actions. Test that a parent cannot access draft content or reviewer tools.


---

# SOURCE FILE: `prompts/11_RELEASE_HARDENING.md`

# Prompt 11 — Release hardening and production-readiness review

Act as an independent release engineering and child-safety review team.

Run the full QA plan. Inspect:
- Build stability.
- Navigation and accessibility.
- Authentication and family isolation.
- Firestore and Storage rules.
- Data retention/deletion.
- Offline and sync.
- AI safety and grounding.
- Content age suitability and safety review status.
- Subscription entitlements.
- Analytics data minimisation.
- Crash and error handling.
- Privacy notices and consent flows.

Classify every finding P0/P1/P2/P3. Do not claim production readiness if any P0/P1 issue remains or if required academic, privacy, legal, security or child-safety sign-offs are missing.

Return:
1. Test results with evidence.
2. Open defects.
3. Demo-only vs production functionality.
4. Required human sign-offs.
5. Release recommendation: No-Go / Limited Pilot / Production Candidate.


---

# SOURCE FILE: `prompts/12_IOS_AND_WEB_PORTABILITY.md`

# Prompt 12 — Prepare the shared backend for iOS and web clients

Do not generate iOS or web clients in this task. Prepare the Android codebase and backend for future clients.

- Extract platform-independent domain models and validation rules.
- Document service/API contracts.
- Document authentication and family authorisation.
- Document Firestore schema and indexes.
- Document AI request/response contracts.
- Ensure curriculum IDs and competency IDs are stable.
- Avoid storing business rules only inside Compose screens.
- Identify platform-specific capabilities and dependencies.
- Produce an iOS client integration guide and responsive web client integration guide.

Do not claim Google AI Studio can directly generate a native iOS app if that is not supported in the current workspace.


---

# SOURCE FILE: `prompts/13_PROMPT_FOR_VISUAL_REVIEW.md`

# Prompt 13 — Visual and interaction audit

Inspect the running Android app in the emulator. Review every screen at common phone and tablet dimensions.

Assess:
- Brand consistency.
- Typography and readability.
- Layout hierarchy.
- Touch target size.
- Navigation clarity.
- Empty/loading/error/offline states.
- Parent comprehension.
- Accessibility and TalkBack semantics.
- Child-mode restrictions.
- Visual overload and unnecessary gamification.

Do not just provide critique. Fix issues that can be safely fixed in code. Provide before/after descriptions and list remaining issues. Do not introduce decorative visuals that obscure parent tasks.