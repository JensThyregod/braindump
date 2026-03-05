# Review, Improvements, and New Ideas

> Back to [Overview](00-overview.md)

This document reviews the existing brainstorm (docs 00–03) and proposes improvements, extensions, and ideas that haven't been covered yet. Organized from highest impact to exploratory.

---

## 1. Response Time as a Mastery Signal

**Gap:** The current system is purely binary -- correct or incorrect. But *how long* a student takes to answer reveals a lot about the quality of their understanding.

A student who solves `7 × 8` correctly in 2 seconds has automated the skill. A student who takes 45 seconds and gets the same answer may be counting or deriving it -- technically correct, but not fluent. These represent meaningfully different mastery levels that the current Beta update ignores entirely.

**Proposal:**

Track `response_time_seconds` per attempt. Compute a **fluency modifier** that scales the evidence weight:

```
function fluency_modifier(response_time, expected_time, max_time):
    if response_time <= expected_time:
        return 1.0  // fast answer, full credit
    elif response_time >= max_time:
        return 0.5  // very slow, half credit (still correct, but not fluent)
    else:
        // Linear interpolation between full and half credit
        t = (response_time - expected_time) / (max_time - expected_time)
        return 1.0 - 0.5 * t
```

For correct answers, the fluency modifier reduces `w_correct`. The intuition: a slow correct answer is weaker evidence of mastery than a fast one. For incorrect answers, response time is less informative (a student might be slow because they're thinking carefully *or* because they're confused), so we leave `w_incorrect` unchanged.

`expected_time` and `max_time` would be per-task metadata, initially authored and later calibrated from aggregate data (similar to how task difficulty is recalibrated in doc 03).

**Impact:** Better mastery estimates, especially for foundational arithmetic skills where fluency (not just accuracy) matters. Also provides a natural hook for "speed drills" as a task type.

---

## 2. Hint System and Scaffolded Problem Solving

**Gap:** The brainstorm has no concept of what happens when a student is stuck on a task. Currently the only outcome is correct/incorrect. Real learning platforms need a middle ground.

**Proposal:**

Introduce a **hint system** with tiered support:

| Hint Level | What the Student Sees | Scoring Impact |
|---|---|---|
| 0 (no hint) | Just the problem | Full evidence weight |
| 1 (nudge) | "Think about what operation to use first" | 80% evidence weight |
| 2 (procedural) | "First, find a common denominator" | 50% evidence weight |
| 3 (worked example) | Full step-by-step solution shown, then a similar new problem | 0% for the viewed problem; new problem at 70% weight |

The key design decision: **hints reduce the evidence weight, not the correctness.** A student who uses a hint and gets the answer right still gets a (diminished) positive update -- they learned something. This avoids the perverse incentive of never asking for help.

After a Level 3 hint (worked example), the system should immediately serve a **structurally similar** task (same skill, same difficulty, different numbers) to verify the student can apply what they just saw. This requires the task bank to support "sibling tasks" -- groups of structurally equivalent problems.

**Integration with Beta updates:**

```
function effective_weight(base_weight, hint_level):
    hint_penalty = [1.0, 0.8, 0.5, 0.0]
    return base_weight * hint_penalty[hint_level]
```

**Impact:** Transforms the platform from a testing tool into a learning tool. Students who are stuck have a path forward instead of guessing or giving up.

---

## 3. Guessing Detection for Multiple-Choice Tasks

**Gap:** The open question about task types (multiple choice, free input, step-by-step) has implications for scoring that aren't addressed. A correct multiple-choice answer on a 4-option question has a 25% chance of being a pure guess. Free-input correct answers are much stronger evidence.

**Proposal:**

Apply a **task-type discount** to evidence weights for formats with guessable answers:

| Task Type | Correct Weight Modifier | Incorrect Weight Modifier |
|---|---|---|
| Free input | 1.0 | 1.0 |
| Multiple choice (4 options) | 0.7 | 1.2 |
| Multiple choice (2 options / true-false) | 0.5 | 1.5 |
| Step-by-step (all steps correct) | 1.2 | 0.8 |

The logic: correct on multiple-choice is weaker evidence (could be a guess), so we discount it. Incorrect on multiple-choice is stronger evidence (they couldn't even guess right). Step-by-step correct is *stronger* than free-input because the student demonstrated the process, not just the answer.

Additionally, combine with response time: a multiple-choice answer given in under 2 seconds is more likely a guess than one that took 15 seconds. A **rapid-correct on MC** could receive an even steeper discount (e.g., 0.4 weight).

**Impact:** More accurate mastery estimates across mixed task types. Prevents students from "grinding" easy multiple-choice tasks to inflate their scores.

---

## 4. Session-Level Awareness

**Gap:** The algorithm thinks one task at a time. It doesn't model what's happening across a study session. A student who has answered 40 problems in a row may be fatigued. A student on a hot streak may be in a flow state. The current system is blind to both.

**Proposal:**

Track session-level signals and use them to modulate recommendations:

### Fatigue Detection

Monitor a rolling accuracy window within a session. If accuracy drops significantly from the session average (e.g., last 5 tasks are 20% correct but session average is 70%), the system should:

1. Reduce task difficulty within the current skill
2. After 2 more failures, switch to a different (possibly easier or more mastered) skill for variety
3. After sustained low performance, suggest a break: "Great effort! You've practiced 35 tasks. Want to take a break and come back fresh?"

### Flow State Preservation

If a student is answering quickly and correctly on a particular skill, avoid switching away from it too aggressively. The Thompson Sampling may want to explore other skills, but interrupting a flow state is costly. Add a **momentum bonus** that keeps the student on the current skill for a few more tasks when they're on a streak:

```
function should_continue_current_skill(session, current_skill):
    recent = session.last_n_attempts(current_skill, n=5)
    if len(recent) >= 3 and all_correct(recent):
        return random() < 0.7  // 70% chance to stay on this skill
    return false
```

### Session Goals

Allow users to set micro-goals: "I want to practice Fractions for 15 minutes" or "I want to do 20 problems today." The system respects these preferences while still being adaptive within the chosen scope.

**Impact:** Better learning outcomes (fatigue is a real learning killer), higher engagement, and a more "human" experience that doesn't feel like an algorithm treating you as a state machine.

---

## 5. Error Pattern Analysis

**Gap:** The system records correct/incorrect but doesn't analyze *how* the student is wrong. Two students who both score 40% on Fractions might have completely different problems:

- Student A consistently makes errors when the denominators are different (doesn't understand common denominators)
- Student B gets the operations right but makes arithmetic errors in the final step

These students need different interventions, but the current system treats them identically.

**Proposal:**

For task types that support it (free input, step-by-step), introduce **error tagging**:

1. **Authored error tags:** Task authors pre-define common wrong answers and tag them with error types. For example, a fraction addition task `1/3 + 1/4` might tag:
   - Answer `2/7` → "added numerators and denominators separately" (conceptual error)
   - Answer `7/13` → unclear process (random error)
   - Answer `7/11` → arithmetic error in final step

2. **Error-type skill mapping:** Error types map to specific sub-skills or prerequisites. "Added numerators and denominators" maps to the sub-skill "common denominators." This lets the gap detection system be more precise -- instead of just seeing "Fractions is weak," it can see "common denominators specifically is the gap."

3. **Pattern detection:** If a student makes the same error type 3+ times across different tasks, surface a targeted intervention: a mini-lesson, a specific hint, or a task designed to address that exact misconception.

This is a significant content authoring effort, so it should be implemented incrementally -- start with the most common error patterns for the highest-traffic skills.

**Impact:** Turns the platform from "you're wrong, try again" into "I see *why* you're wrong, let me help you with that specific thing." This is the difference between a drill tool and an intelligent tutor.

---

## 6. Anti-Repetition and Task Variety

**Gap:** There's no mechanism to prevent serving the same task twice, or to ensure variety within a skill. A student could see the same problem multiple times and memorize the specific answer rather than learning the skill.

**Proposal:**

### Short-Term Anti-Repetition

Maintain a **recent task buffer** per user (last ~50 tasks served). Never serve a task that's in the buffer. This is simple and effective.

### Structural Variety

When selecting a task for a skill, diversify across task sub-types. For "Fractions," this means alternating between:
- Addition of fractions
- Subtraction of fractions
- Comparison of fractions
- Word problems involving fractions
- Visual/diagrammatic fraction tasks

Track which sub-types the student has seen recently and bias selection toward less-practiced sub-types.

### Task Exhaustion Handling

For skills with small task banks, track how many unique tasks a student has seen. Once they've seen >80% of available tasks for a skill, flag it for content authors ("Fractions needs more tasks -- users are cycling through the bank"). In the meantime, re-serve older tasks but with maximum spacing.

**Impact:** Prevents memorization-based gaming, ensures broader skill coverage, and provides a feedback loop for content creation priorities.

---

## 7. Confidence-Aware Display

**Gap:** The display layer maps Beta mean to mastery levels but discards the uncertainty information. A student at Beta(5, 5) (mean 0.50, moderate uncertainty) and Beta(50, 50) (mean 0.50, very low uncertainty) both show as "Developing," but they represent very different situations.

**Proposal:**

Add a subtle **confidence indicator** to the display layer. Not a number -- that would be confusing -- but a visual cue:

| Uncertainty Level | Visual Treatment |
|---|---|
| High (few attempts) | Mastery level shown with a "?" or pulsing/shimmering border -- "we're still learning about this" |
| Medium | Normal display |
| Low (many attempts) | Solid, stable appearance -- "this is a confident assessment" |

The "Not Yet Assessed" state already handles the extreme case (< `min_attempts`). This extends the idea to show the difference between "we think you're Developing based on 5 attempts" vs. "we're quite sure you're Developing based on 25 attempts."

This also helps manage expectations: if a student sees a shimmering "Competent" badge, they understand it might shift after a few more tasks, which feels less jarring than a stable-looking "Competent" suddenly dropping to "Developing."

**Impact:** More honest communication with the user. Reduces surprise when scores shift. Subtle enough not to overwhelm but informative enough to set expectations.

---

## 8. Goal Setting and Deadline-Aware Recommendations

**Gap:** The system optimizes for "what should the student learn next" in a vacuum. But students often have external constraints: an exam next Tuesday, a specific topic they need for another class, a personal goal to master algebra by summer.

**Proposal:**

### User-Set Goals

Allow users to set goals like:
- "I want to master Fractions" (skill target)
- "I have a test on Chapter 5 topics next Friday" (deadline + topic set)
- "I want to reach Proficient in all Algebra skills" (broad target)

### Goal-Influenced Recommendations

When a goal is active, the recommendation algorithm applies a **goal affinity bonus** during Thompson Sampling. Skills on the path to the goal (in the DAG) get a multiplier on their sampling score:

```
function goal_adjusted_score(base_score, skill, active_goals, dag):
    max_affinity = 1.0
    for goal in active_goals:
        if skill in dag.path_to(goal.target_skills):
            distance = dag.distance(skill, goal.target_skills)
            urgency = max(0, 1 - days_remaining(goal) / 30)
            affinity = (1.0 / (1 + distance)) * (1 + urgency)
            max_affinity = max(max_affinity, affinity)
    return base_score * max_affinity
```

Skills directly relevant to an urgent goal get strongly boosted. Skills on the path to a distant goal get a mild boost. Skills unrelated to any goal are unaffected.

### Pacing Feedback

If a goal has a deadline, estimate whether the student is on track: "At your current pace, you'll likely reach Proficient in Fractions by March 20 -- 5 days before your test." If they're behind: "You might need to practice a bit more to hit your goal -- try 15 extra minutes this week."

**Impact:** Transforms the platform from pure exploration into a tool that respects real-world constraints. Critical for school-age users who have exams and curricular timelines.

---

## 9. Multi-Attempt and Retry Policy

**Gap:** No mention of what happens when a student submits a wrong answer. Can they try again? How many times? Does a second attempt count differently?

**Proposal:**

Define a clear retry policy:

| Attempt | Scoring Impact |
|---|---|
| 1st attempt correct | Full positive weight |
| 1st attempt incorrect, 2nd correct | 40% positive weight (they learned from the error, but needed a retry) |
| 1st attempt incorrect, 2nd incorrect | Full negative weight (applied once on the 1st miss, 2nd miss ignored to avoid double-penalizing) |
| Skip / give up | 70% negative weight (weaker signal than an actual wrong answer -- they might have known it but lost patience) |

Allow a maximum of **2 attempts** per task. After the 2nd miss, show the correct answer and explanation, then move on. This prevents frustration loops while still giving students a chance to self-correct.

The key principle: **the first attempt is the "real" measurement.** Retries are a learning mechanism, not a scoring mechanism.

**Impact:** Clearer behavioral expectations, better learning (immediate feedback on errors), and cleaner data for the scoring model.

---

## 10. DAG Maintenance and Content Authoring

**Gap:** The brainstorm treats the skill DAG and task bank as pre-existing. In practice, creating and maintaining these is one of the hardest parts of building the platform.

**Proposal:**

### DAG Governance

- Define a **DAG schema** with required metadata per node: skill name, description, grade-level range, estimated time-to-mastery, and prerequisite justification (why this edge exists).
- Use **versioned DAGs**. When the DAG changes (new skills added, edges modified), existing users' skill states need migration. Define a strategy: new skills start at Beta(1,1), removed edges don't affect existing data, renamed skills carry over their state.
- Plan for a **DAG editor tool** (even a simple one) rather than hand-editing a data file. Visualize the graph while editing to catch cycles and orphaned nodes.

### Task Authoring Pipeline

- Define a **task schema**: primary skill, secondary skills, difficulty (1-5), expected solve time, task type (MC/free-input/step-by-step), hint text per level, common error tags.
- Require **minimum task bank size** per skill before the skill goes live (e.g., 10 tasks minimum, 20 recommended). Skills with too few tasks should be flagged on a dashboard.
- Build a **task quality dashboard** that surfaces: tasks with anomalous success rates, tasks where calibrated difficulty diverges >2 levels from authored difficulty, tasks that students frequently skip.
- Consider **procedurally generated tasks** for arithmetic and basic algebra skills (e.g., generate random fraction addition problems). This dramatically expands the task bank for foundational skills and solves the anti-repetition problem. Author the *template*, not each individual problem.

**Impact:** Without this, the platform has no content. This is less glamorous than algorithm design but is an existential dependency.

---

## 11. Procedural Task Generation

**Gap:** Related to the above but deserves its own section. Many math skills (especially at lower levels) lend themselves to procedural generation: `a + b` where a and b are random integers, fraction arithmetic with random denominators, equation solving with random coefficients.

**Proposal:**

Define **task templates** alongside hand-authored tasks:

```
TaskTemplate {
    skill_id: "fraction_addition"
    template: "{a}/{b} + {c}/{d} = ?"
    parameters:
        a: random_int(1, 9)
        b: random_choice([2, 3, 4, 5, 6, 8, 10])
        c: random_int(1, 9)
        d: random_choice([2, 3, 4, 5, 6, 8, 10])
    constraints:
        - a < b              // proper fractions
        - c < d
        - b != d             // require finding common denominator
    difficulty_formula: base_difficulty(2) + (1 if max(b,d) > 6 else 0)
    answer_formula: simplify(a/b + c/d)
}
```

Benefits:
- **Infinite task pool** for foundational skills -- no repetition, no memorization
- **Automatic difficulty scaling** -- larger numbers, more complex denominators, etc.
- **Automatic answer validation** -- the system knows the correct answer without an author specifying it
- **Error tag generation** -- common wrong answers can be predicted algorithmically (e.g., `(a+c)/(b+d)` for the "added numerators and denominators" error)

Generated tasks should be interleaved with hand-authored tasks (which tend to be more creative -- word problems, visual tasks, real-world applications).

**Impact:** Solves the content scaling problem for ~60% of skills at the foundational/intermediate level. Frees content authors to focus on the creative, hard-to-generate tasks.

---

## 12. Accessibility and Learning Differences

**Gap:** No discussion of accommodating different learning needs. This matters both ethically and practically -- a significant portion of the target audience will have dyscalculia, ADHD, dyslexia, or other learning differences.

**Considerations:**

- **Extended time:** Don't penalize response time for users who have flagged accessibility needs (or disable the fluency modifier from idea #1).
- **Font and layout:** Support dyslexia-friendly fonts (OpenDyslexic), high-contrast modes, and adjustable text sizes.
- **ADHD-aware session design:** Shorter sessions with more frequent celebrations, optional timers ("let's do 5 more problems"), and variety to maintain engagement.
- **Dyscalculia support:** Option to display number lines, visual representations of quantities, and concrete manipulatives alongside abstract notation.
- **Screen reader compatibility:** Math notation must be accessible (MathML or properly labeled images). Task interfaces need full keyboard navigation.
- **Reduced motion:** Animations (level-up celebrations, skill tree effects) should respect `prefers-reduced-motion`.

These don't require algorithm changes -- they're UX-layer concerns -- but they should be designed in from the start rather than retrofitted.

**Impact:** Broader audience reach, ethical responsibility, and in Denmark specifically, compliance with accessibility regulations for educational platforms.

---

## 13. Teacher and Classroom Integration

**Gap:** Listed as an open question in the overview. This deserves deeper exploration because teacher adoption is often the path to student adoption in educational platforms.

**Proposal:**

### Teacher Dashboard

A read-only view (at minimum) where teachers can see:
- **Class-level heatmap:** Which skills are the class collectively strong/weak on? This informs lesson planning.
- **Per-student summary:** Where each student stands, what they've been practicing, and whether anyone is stuck. No raw Beta distributions -- show the same mastery levels the students see.
- **Struggling student alerts:** Automatic flags for students who have been below `struggle_threshold` on the same skill for >N attempts, or who haven't logged in for >7 days.
- **Progress over time:** Trend lines showing class and individual improvement week-over-week.

### Teacher-Directed Practice

Allow teachers to **assign specific skills or tasks** that override the recommendation algorithm. "This week, everyone should practice Fractions." The system still adapts difficulty within the assigned skill, but the skill selection is locked.

This requires a simple override mechanism:

```
function recommend_next_task(user_state, dag, task_bank, teacher_override=null):
    if teacher_override:
        chosen_skill = teacher_override.skill
        return select_difficulty(chosen_skill, user_state, task_bank)
    // ... normal recommendation flow
```

### Class Anonymized Benchmarks

Let students optionally see how they compare to the class average (anonymized). "You're in the top 30% for Fractions in your class." This must be opt-in and carefully framed to avoid discouragement -- only show it for skills where the student is at or above average, or frame it as "most of the class is still working on this too."

**Impact:** Teacher buy-in is the biggest growth lever for educational platforms in school settings. Even a basic dashboard dramatically increases the platform's value proposition for schools.

---

## 14. Motivation and Gamification System

**Gap:** The brainstorm mentions celebrations and progress framing but doesn't design a coherent motivation system. Gamification done well drives sustained engagement; done poorly, it feels hollow.

**Proposal:**

### Streak System

- **Daily practice streak:** "You've practiced 7 days in a row!" Streaks motivate return visits.
- **Skill streak:** "5 correct in a row on Fractions!" Drives focused practice.
- **Streak protection:** Allow 1 "freeze day" per week so a missed day doesn't reset a long streak. This reduces anxiety around streaks.

### Achievement System

Define achievements that reward different behaviors:

| Achievement | Trigger | Purpose |
|---|---|---|
| "First Steps" | Complete first 5 tasks | Onboarding |
| "Explorer" | Attempt tasks in 5 different skills | Breadth |
| "Deep Diver" | Reach Proficient in any skill | Depth |
| "Comeback Kid" | Improve a skill from Beginning to Competent | Persistence |
| "Speed Demon" | Answer 10 tasks correctly in under 5 minutes | Fluency |
| "Bridge Builder" | Master all prerequisites for a new frontier skill | DAG awareness |
| "Helping Hand" | Use hints and still get the answer right | Learning |

### XP and Leveling (Optional)

A simple XP system where every correct answer gives XP (scaled by difficulty), with a global "level" that increases over time. This gives a sense of overall progress independent of any specific skill. Keep it lightweight -- the mastery levels per skill are the primary feedback. XP is just a secondary "total effort" metric.

### Weekly Challenges

"This week's challenge: improve your score in 3 different skills." Provides short-term goals for users who haven't set their own.

**Impact:** Sustained engagement over weeks and months. The brainstorm's algorithm is excellent, but without motivation mechanics, users may not return enough for the algorithm to work.

---

## 15. Analytics and Observability

**Gap:** No discussion of how platform operators monitor and improve the system. With this many moving parts (DAG, recommender, scoring, task recalibration), things will go wrong, and you need to see it.

**Proposal:**

### System Health Metrics

- **Recommendation distribution:** What fraction of tasks are gap-fill vs. frontier vs. review? If gap-fill dominates, the task bank may have miscalibrated prerequisites.
- **Frontier size distribution:** How many frontier skills does the average user have? If most users have 0 or 1, the DAG might be too linear.
- **Mastery velocity:** Average time from first attempt to mastery per skill. Skills that take dramatically longer than peers at the same depth may be under-resourced or have a DAG problem.
- **Task recalibration drift:** How far are calibrated difficulties moving from authored difficulties? Large systematic drift means content authors need guidance.
- **Thompson Sampling entropy:** If the same skill keeps being selected for a user, the sampling may be stuck. Monitor selection diversity.

### User Health Metrics

- **Churn risk:** Users whose login frequency is declining, or who are stuck on the same skill for many sessions.
- **Frustration signals:** High rates of skipping tasks, short session lengths, or repeated failures without using hints.
- **Progress velocity:** Users who are advancing through the DAG faster or slower than expected.

### A/B Testing Framework

With so many tunable parameters (`prereq_threshold`, `mastery_threshold`, `max_evidence`, `review_probability`, etc.), the platform needs a structured way to test parameter changes on subsets of users and measure impact on learning outcomes, engagement, and retention.

**Impact:** Without observability, you're flying blind. The algorithm is a complex system, and complex systems need monitoring.

---

## 16. Offline and Degraded-Mode Support

**Gap:** No mention of what happens when the student loses connectivity or the server is slow. For a school setting (where WiFi can be unreliable), this matters.

**Proposal:**

- **Pre-fetch a task buffer:** When the app loads, pre-fetch the next 5-10 recommended tasks with their hints. If connectivity drops, the student can continue practicing from the buffer.
- **Queue answers for sync:** Correct/incorrect answers are stored locally and synced when connectivity returns. The Beta updates happen server-side on sync.
- **Graceful degradation:** If pre-fetch isn't possible, show a "practice mode" with previously seen tasks (no new scoring, just reinforcement).

**Impact:** Reliability in real-world school environments. Nothing kills engagement like "loading..." screens in the middle of a practice session.

---

## 17. Cross-Skill Transfer During Normal Practice

**Gap:** The onboarding diagnostic propagates priors through the DAG (correct on Fractions → warm priors on prerequisite Multiplication). But during normal practice, this propagation doesn't happen -- each skill is updated independently.

**Proposal:**

Consider a lightweight version of DAG propagation during normal practice. If a student masters a skill that was previously a gap, automatically give a small positive nudge to its dependent skills' priors:

```
function on_mastery_achieved(skill, user_state, dag):
    for dependent in dag.dependents(skill):
        if user_state[dependent].total_attempts == 0:
            // Only nudge untested dependents
            user_state[dependent].alpha += 0.3
```

This is much weaker than the onboarding propagation (additive 0.3 vs. multiplicative priors) and only applies to untested skills. The intuition: if you just mastered Fractions, you might be slightly better at Decimals than a true Beta(1,1) would suggest, even if you haven't tried Decimals yet.

**Impact:** Smoother progression through the DAG. Reduces the "cold restart" feeling when moving to a new branch.

---

## 18. Handling the "Almost Mastered" Plateau

**Gap:** The algorithm efficiently gets students from "not started" to "developing" but doesn't address a common learning pattern: the plateau at 70-80% mastery where students feel stuck. They're good enough to get most problems right but can't break through to mastery.

**Proposal:**

When a student has been between `prereq_threshold` (0.60) and `mastery_threshold` (0.85) on a skill for more than N attempts (e.g., 15) without significant improvement, the system should:

1. **Increase task difficulty** within the skill -- they may need harder problems to push past the plateau, not more of the same.
2. **Surface different task types** -- if they've been doing multiple choice, switch to free input. If they've been doing computation, switch to word problems.
3. **Offer targeted mini-lessons** -- "You're close to mastering Fractions! Here's a quick tip about [specific concept]."
4. **Temporarily boost the skill's Thompson Sampling weight** -- ensure they keep practicing it rather than the system routing them to other frontier skills.

Detection:

```
function is_plateaued(skill_state, window=15):
    if skill_state.total_attempts < window:
        return false
    mean = skill_state.alpha / (skill_state.alpha + skill_state.beta)
    return 0.60 <= mean <= 0.85 and skill_state.total_attempts > window
```

**Impact:** Addresses one of the most frustrating experiences in skill-based learning. The difference between a student who plateaus and quits vs. one who breaks through is often just a change in approach.

---

## Summary of Proposed Additions

| # | Idea | Category | Effort | Impact |
|---|------|----------|--------|--------|
| 1 | Response time as mastery signal | Algorithm | Medium | High |
| 2 | Hint system with scaffolded support | UX + Algorithm | High | Very High |
| 3 | Guessing detection for MC tasks | Algorithm | Low | Medium |
| 4 | Session-level awareness (fatigue, flow) | Algorithm + UX | Medium | High |
| 5 | Error pattern analysis | Algorithm + Content | Very High | Very High |
| 6 | Anti-repetition and task variety | Algorithm | Low | Medium |
| 7 | Confidence-aware display | UX | Low | Low-Medium |
| 8 | Goal setting and deadline-aware recs | Algorithm + UX | Medium | High |
| 9 | Multi-attempt / retry policy | Algorithm + UX | Low | Medium |
| 10 | DAG maintenance and content authoring pipeline | Infrastructure | High | Critical |
| 11 | Procedural task generation | Content + Infrastructure | High | Very High |
| 12 | Accessibility and learning differences | UX | Medium | High |
| 13 | Teacher and classroom integration | UX + Backend | High | Very High |
| 14 | Motivation and gamification | UX | Medium | High |
| 15 | Analytics and observability | Infrastructure | Medium | High |
| 16 | Offline / degraded-mode support | Infrastructure | Medium | Medium |
| 17 | Cross-skill transfer during practice | Algorithm | Low | Low-Medium |
| 18 | "Almost mastered" plateau handling | Algorithm | Low | Medium |

### Suggested Priority Order for Implementation

**Phase 1 -- Foundation (must-have for launch):**
- #10 DAG maintenance and content authoring pipeline
- #9 Multi-attempt / retry policy
- #6 Anti-repetition
- #11 Procedural task generation (for arithmetic skills at minimum)

**Phase 2 -- Learning quality (what makes it a tutor, not just a drill):**
- #2 Hint system
- #1 Response time signals
- #5 Error pattern analysis (start with top 5 skills)
- #4 Session-level awareness

**Phase 3 -- Engagement and growth:**
- #14 Motivation and gamification
- #13 Teacher dashboard
- #8 Goal setting
- #12 Accessibility

**Phase 4 -- Refinement:**
- #3 Guessing detection
- #7 Confidence-aware display
- #15 Analytics and observability
- #18 Plateau handling
- #17 Cross-skill transfer
- #16 Offline support
