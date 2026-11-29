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