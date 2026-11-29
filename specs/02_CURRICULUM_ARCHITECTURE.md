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
