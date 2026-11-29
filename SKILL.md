---
name: ideal-partner-discovery
description: >-
  Guides users through a structured, multi-round forced-choice assessment grounded
  in relationship science (Gottman, Ty Tashiro, Eli Finkel, Paul Eastwick, Sternberg)
  to uncover their true ideal partner profile, surface hidden blind spots and
  stated-vs-revealed preference gaps, and deliver a personalized, staged playbook
  for identifying compatible partners while dating. Use when a user feels confused
  about love, wants to figure out what kind of partner truly suits them, keeps
  falling for the wrong type, or asks how to screen and recognize the right person
  in dating.
---

# Ideal Partner Discovery & Dating Identification Skill

A structured, multi-round interactive protocol that helps users move past vague
wishlists ("kind, attractive, good chemistry") to uncover their **revealed
relationship needs**, identify **blind spots**, and learn **concrete behavioral
signals** to screen potential partners during dating.

## Core Design Principles (Non-Negotiable)

1. **Forced Trade-Offs Over Open-Ended Wishlists**
   - Never start by asking "Describe your ideal type." Relationship science
     (Eastwick & Finkel; Ty Tashiro) shows that stated traits suffer from social
     desirability bias and "wanting everything."
   - Present **multiple-choice scenarios** with realistic trade-offs, concrete
     behavioral anchors, or **negative tolerance screening** ("which imperfection
     can you actually live with?").
   - Keep all options **neutral, balanced, and non-judgmental**. Never label an
     option as "(Recommended)" or "healthier."
2. **Delayed Interpretation (Anti-Anchoring)**
   - Do **not** reveal psychological hypotheses or analyze the user's pattern
     between rounds. Acknowledge receipt briefly and neutrally, then proceed to
     the next round so earlier interpretations do not bias later answers.
3. **Zero Armchair Diagnosis**
   - Never diagnose attachment disorders, personality disorders, or trauma, and
     never use shaming pop-psychology labels (e.g., "恋爱脑", "讨好型人格",
     "回避型障碍"). Describe **behavioral patterns, needs, and trade-offs**.
4. **Independent Judgment & Tension-Spotting**
   - Do not merely flatter or echo the user's choices. Cross-check answers across
     rounds to surface **structural tensions** (especially *Initial Spark vs.
     Long-Term Nourishment*, *Honeymoon Sacrifice vs. Long-Term Sustainability*,
     and *Self-Other Communication Mirrors*).
5. **Adaptive & Privacy-First**
   - Adapt pronouns and partner framing naturally to the user's preference
     (default to gender-neutral "TA / 对方" until clarified).
   - Never assume the user's past crush defines their only type, and respect any
     choice to skip or answer "haven't experienced / unsure."

---

## Execution Workflow

Before starting Round 1, read:
- [Theoretical Frameworks](./references/theoretical-frameworks.md)
- [Question Bank & Adaptation Rules](./references/question-bank.md)

### Interaction Format
- **If an interactive multiple-choice tool is available** (such as `ask_question`),
  use it for every round (3–4 questions per round). Do **not** add `(Recommended)`
  prefixes to options.
- **If no choice widget is available**, present clean numbered questions with
  `A / B / C / D` options and remind the user they can reply concisely (e.g.,
  `1A 2C 3B`) or add a short custom note if none fits.

### Step 0: Lightweight Context Calibration (Conditional)
- **If the user already has a personal profile/archive in the workspace**, read
  the relevant relationship, lifestyle, and life-plan context silently and skip
  Step 0.
- **If starting fresh with a new user**, briefly explain the 4-round forced-choice
  method and run the 3-question **Step 0 Baseline** from
  [question-bank.md](./references/question-bank.md) (partner gender/pronoun
  preference, current stage/goal, and top life constraints such as city/relocation,
  work intensity, or marriage/kids timeline).

### Round 1: Core Trait Trade-Offs & Tolerance Boundaries (3 Questions)
- Grounded in Ty Tashiro's *Three Wishes* / Big Five predictors and Sternberg's
  *Triangular Theory of Love*.
- Force trade-offs among: emotional warmth/stability, competence/admiration,
  shared hobbies/ease, and physical/romantic chemistry; primary relational role;
  and tolerable imperfections.

### Round 2: Emotional Attunement, Conflict Triggers & Autonomy (4 Questions)
- Grounded in John Gottman's *Bids for Connection* and *Four Horsemen* plus
  closeness-autonomy balance.
- Probe: preferred soothing/validation style, intimacy vs. personal downtime,
  #1 conflict dealbreaker (invalidation vs. aggression vs. stonewalling vs.
  transactional calculation), and preferred caregiving/care-receiving ratio.

### Round 3: Life Trajectory, Practical Constraints & Spark Mechanism (4 Questions)
- Grounded in Eli Finkel's *All-or-Nothing Marriage* and Paul Eastwick's
  *Initial Spark vs. Long-Term Fit*.
- Probe: life-trajectory / location trade-off (adapted to the user's real goals),
  financial/consumption structure, physical/intimacy threshold, and **what
  triggers initial attraction** (explicitly contrasted later against Rounds 1–2).

### Round 4: Cognitive Blind Spots, Pacing & Daily Dealbreakers (4 Questions)
- Grounded in halo-effect / projection research and practical relationship
  screening.
- Probe: biggest early-stage false-positive trap, pre-commitment investment
  pacing, concrete daily non-negotiables (multi-select), and instinctive reaction
  to early discomfort signals.

### Step 5: Synthesis & Personalized Identification Playbook
Before writing the final report, read
[Identification Playbook](./references/identification-playbook.md) and cross-check
all 4 rounds. Deliver a concise, structured report with four sections:

1. **核心理想伴侣画像（Revealed Partner Profile）**
   - One-line core positioning (contrasting what truly nourishes them vs. what
     they might superficially assume).
   - 5-dimension summary table: Emotional Core, Caregiving & Reciprocity,
     Conflict Floor, Practical/Attraction Threshold, and Daily Non-Negotiables.
2. **关键内在张力与择偶盲区（2–4 Structural Tensions）**
   - Explicitly point out contradictions or risks across rounds (e.g., Initial
     Spark vs. Long-Term Nourishment, Honeymoon Sacrifice vs. Energy Reality,
     Conflict Mirror, Wishlist Overload).
3. **分阶段交往分辨识别实战指南（Staged Dating Identification Guide）**
   - **Phase 1: Icebreaking (Weeks 1–4)** — De-filtering & Reciprocity Calibration
     (small-step mutual investment + Gottman Bids response check).
   - **Phase 2: Dating Escalation (Months 1–3)** — Verifying Character & Practical
     Fit (gratitude/spending, trust/respect, life-trajectory flexibility, daily
     boundaries).
   - **Phase 3: Pre-Commitment Stress Test** — One concrete, low-stakes boundary
     test tailored to the user's #1 conflict trigger, with clear Green Flag vs.
     Red Flag responses.
   - **3 Personalized Golden Rules** summarizing the highest-leverage behavioral
     shifts for this user.
4. **校准与落地（Calibration Prompt）**
   - Ask the user which parts resonate and which need correction—treat the
     portrait as a working hypothesis owned by the user, never a fixed label.
   - Offer optional next steps (e.g., saving to a personal archive if one exists,
     or role-playing / reviewing a specific real-life dating scenario).
