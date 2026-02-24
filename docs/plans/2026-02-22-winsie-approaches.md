# Winsie — Product Approaches

> **Date:** 2026-02-22
> **Status:** Approach A selected for development

## Context

### What We're Building
Winsie is a **proactive parenting operating system** for co-parents of 3-6 year olds. It turns evidence-based behavioral strategies into a shared, structured daily system that both parents run together.

### Key Decisions Made

| Decision | Choice | Rationale |
|---|---|---|
| Age range | 3-6 years | Peak boundary-testing phase; no competitor serves this with actionable behavior tools |
| Primary user | Co-parenting pair | Consistency between caregivers is the #1 lever; natural network effect |
| Core JTBD | Proactive parenting system | Prevent fires > fight fires; routines, charts, shared rules |
| Interaction model | Guided setup + daily dashboard | Structure once, run daily with lightweight tracking |
| Monetization | Freemium + subscription | Free core gets both parents in; premium for co-parent sync + deeper tools |
| Platform | iOS first | Highest-paying family app demographic; faster iteration |

### Competitive Landscape

| App | Core Job | What It Does Well | Gap Winsie Fills |
|---|---|---|---|
| **Babyspark** | Daily dev activities by age (0-5) | Personalized activities, milestone tracking, streaks | Activities only — no behavior management, no parent coaching, no co-parent alignment |
| **Cozi** | Family schedule/list coordination | Shared calendar, shopping lists, meal planning | Pure logistics tool — zero parenting guidance or child behavior support |
| **Duolingo** | Gamified language learning | Streaks, leagues, XP, habit formation | UX/engagement patterns to borrow (not a parenting tool) |
| **Wonder Weeks** | Predict developmental leaps (0-20mo) | Timed predictions, anxiety→reassurance content | Stops at 20 months; no actionable scripts; passive "read about it" model |

**White space:** No app provides a shared behavioral operating system for parents of preschoolers. The closest analogs are parenting books (How To Talk So Little Kids Will Listen, 1-2-3 Magic) — but books don't sync between parents, track behavior, or adapt to your family's specific rules.

---

## The Three Approaches

### Approach A: "The Parenting Playbook" (Selected)

**One-line:** A structured, opinionated operating system where both parents set up shared rules, scripts, and routines — then run them daily from a shared dashboard.

**How it works:**

1. **Guided onboarding** walks both parents through setting up:
   - 3 non-negotiable family rules (safety, respect, routines)
   - Exact consequences for each rule
   - Bedtime/morning visual routine charts
   - Pre-written scripts for common situations (with customization)

2. **Daily dashboard** ("Today" screen) shows:
   - Today's focus behavior (from current 2-week "behavior sprint")
   - Quick-access scripts for active situations
   - Incident log (one-tap: hitting, tantrum, refusal, bedtime battle)
   - "Special time" reminder + timer
   - Both parents' activity (who logged what)

3. **Weekly retro** (built-in, 20-minute guided session):
   - What's breaking? (auto-populated from incident data)
   - What's triggering? (pattern detection from logs)
   - One experiment for next week
   - Definition of done

4. **Behavior sprints** (2-week focused cycles):
   - Pick 1-2 target behaviors
   - Track metrics (e.g., hitting incidents/day, bedtime lights-out time)
   - Celebrate progress, adjust if stalling

**Core methodology embedded:**
- Connection before correction → "Special time" timer + reminders
- Fewer rules, tighter enforcement → Guided 3-rule setup
- Replace lectures with scripts → Script library, quick-access during incidents
- Visual structure → Shareable routine charts (morning, bedtime, transitions)
- Immediate, small consequences → Decision trees per rule
- Specific praise → "Catch a win" prompts throughout the day
- Agile parenting → Weekly retro + behavior sprints

**Strengths:**
- Strongest differentiation — nothing like this exists in the market
- Co-parent sync is a natural network effect and retention driver
- Content is reusable (scripts, charts) — low ongoing content creation burden
- Maps directly to the evidence-based methodology
- Subscription-worthy: the shared system has ongoing value

**Weaknesses:**
- Opinionated system may feel constraining to some parents
- Requires both parents to engage for full value (single-parent experience is weaker)
- Guided setup is a longer onboarding flow (must be designed carefully to avoid drop-off)

**Why this approach wins:**
The parenting app market is full of *content* (articles, milestones, activities). What's missing is *operations* — a shared system both parents actually run. Winsie's Playbook approach is the only one that treats parenting like a team sport with shared tools, shared data, and shared accountability.

---

### Approach B: "The Situation Library"

**One-line:** A content-forward reference tool where parents browse by situation (hitting, bedtime, transitions) and get decision trees, scripts, and 2-week plans.

**How it works:**

1. **Situation cards** organized by category:
   - Aggression (hitting, biting, throwing)
   - Defiance (refusal, "no," negotiating)
   - Routines (bedtime, morning, leaving the house)
   - Emotional regulation (tantrums, meltdowns, whining)
   - Social (sharing, turn-taking, sibling conflict)

2. Each situation includes:
   - "What's normal at this age" (calibration)
   - Decision tree (if X, then Y)
   - Exact scripts to use
   - Visual tool to generate/print (chart, timer setup)
   - 2-week behavior sprint plan
   - "When to get help" criteria

3. **Personal plan builder:**
   - Save situations to "My Plan"
   - Set reminders for specific strategies
   - Track whether things are improving

**Strengths:**
- Lower barrier to entry — useful even if only one parent uses it
- Easier content model (add situations over time, each is standalone)
- Parents can self-select what's relevant to them
- Browsable, searchable — good for "I need help RIGHT NOW" moments

**Weaknesses:**
- Weaker daily retention (no dashboard loop; opens only when there's a problem)
- Less differentiated from parenting blogs, books, and podcast advice
- Doesn't enforce co-parent consistency (the methodology's core lever)
- Risk of "information without implementation" — parents read but don't change behavior
- Harder to justify a subscription for what feels like a reference library

**When this approach would be better:**
If research showed most users are single parents or one parent is significantly more engaged than the other, a library approach has lower friction. It's also a safer MVP if co-parent sync turns out to be technically complex.

---

### Approach C: "Duolingo for Parenting"

**One-line:** Gamified daily micro-challenges that build parenting skills through streaks, XP, and progress tracking.

**How it works:**

1. **Daily challenges** (2-3 per day, 2-5 minutes each):
   - "Do 10 minutes of special time with your child"
   - "Use the 'two choices' script at dinner tonight"
   - "Catch one good behavior and praise it specifically"
   - "Run the bedtime routine chart without verbal reminders"

2. **Progression system:**
   - XP for completing challenges
   - Streaks for daily consistency
   - Levels unlock new strategies (start simple, build complexity)
   - Both parents see each other's streaks

3. **Skill trees:**
   - "Connection" track (special time, play, noticing)
   - "Structure" track (routines, visual tools, transitions)
   - "Correction" track (scripts, consequences, calm-down)
   - "Teamwork" track (co-parent alignment, retros, consistency)

4. **Weekly "league" / progress view:**
   - Not competitive (parents shouldn't compete)
   - Instead: "family consistency score" — both parents doing the same things

**Strengths:**
- Proven engagement model (Duolingo's habit loop works)
- Very lightweight daily commitment (reduces overwhelm)
- Fun and rewarding for parents who feel defeated
- Clear progression gives a sense of competence
- Gamification drives daily opens (strong retention metric)

**Weaknesses:**
- Gamification can feel patronizing for parenting ("I'm not learning Spanish, I'm raising a child")
- Harder to handle the structural setup (rules, charts) within a challenge model
- Risk of "completing the challenge" becoming the goal instead of actual behavior change
- Doesn't handle crisis moments well (if your kid is hitting, you don't want a daily challenge)
- The methodology requires *system setup* (rules, consequences, charts), not just repeated micro-actions

**When this approach would be better:**
If the target user is a parent who knows what to do but can't build the habit of doing it consistently. The gamification layer motivates daily practice. Could work well as a *feature within* Approach A rather than the core product.

---

## Recommendation: Approach A with Elements of C

**Primary architecture:** Approach A (The Parenting Playbook)
- Guided setup → shared rules, scripts, routines
- Daily dashboard → today's focus, incident tracking, script access
- Weekly retro → data-driven adjustment
- Behavior sprints → 2-week focused improvement cycles

**Borrowed from Approach C:**
- Streak tracking for daily consistency (special time done, scripts used)
- Micro-celebrations when both parents log activity on the same day
- "Catch a win" prompts as lightweight daily challenges
- Progress visualization (incidents trending down, routine compliance trending up)

**Not borrowed from C:**
- No XP/points (parenting isn't a game)
- No leagues or competition between parents
- No skill trees (the system is the curriculum, not a branching path)

**Borrowed from Approach B:**
- Situation-specific content available as reference (scripts, decision trees)
- "What's normal at this age" calibration
- "When to get help" thresholds

This hybrid gives Winsie the structural depth of Approach A, the engagement mechanics of Approach C, and the reference utility of Approach B.

---

## Free vs. Premium Feature Split

### Free Tier
- Family setup (3 rules + consequences)
- 1 routine chart (bedtime OR morning)
- Basic script library (5 core scripts)
- Daily dashboard (single user view)
- Basic incident logging

### Premium ($6.99/mo or $49.99/yr)
- Co-parent sync (shared dashboard, both see each other's logs)
- Full script library (25+ scripts by situation)
- Unlimited routine charts (bedtime, morning, transitions, custom)
- Weekly retro tool (auto-populated from data)
- Behavior sprint tracking with trends
- "Special time" timer with streak tracking
- Printable visual tools (charts, First/Then boards)
- Priority access to new content

### Why this split works
The free tier lets a single parent get value immediately (setup rules, get scripts, track incidents). The paywall triggers when they want to **share it with their partner** — which is exactly when the product becomes most valuable and when they're most likely to pay.

---

## Next Steps
1. Design the core screens (onboarding, daily dashboard, scripts, weekly retro)
2. Define the data model (family, rules, scripts, incidents, routines)
3. Write the PRD with user stories and acceptance criteria
4. Create implementation plan
