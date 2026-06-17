---
name: football-match-analysis
description: Use when the user asks for football/soccer match predictions, win-draw-loss probability analysis, score predictions, or pre-match tactical breakdowns between two teams. Also use when the user provides two team names and wants a data-driven match preview, betting analysis, or statistical comparison. Covers club and international matches.
---

# Football Match Analysis — Five-Dimensional Prediction Model

## Overview

A structured analytical framework that combines traditional football tactical analysis with modern data-driven probability modeling. For any given match (Team A vs Team B), the model evaluates five independent dimensions and synthesizes them into a weighted probability distribution (win/draw/loss) plus score predictions.

## When to Use

- User asks "predict the match between X and Y"
- User requests win/draw/loss probability for a specific fixture
- User wants score prediction (correct score / 波胆)
- User provides team data and asks for a structured pre-match report
- User asks for betting-oriented analysis with risk assessment

**Do NOT use for:**
- Tournament-wide predictions (use the world-cup-prediction skill instead)
- Single-team season analysis (not a match prediction)
- Player performance / fantasy sports predictions
- Historical match result lookup (use web search)

## The Five-Dimensional Model

Follow these five steps in order. Do not skip any dimension. After evaluating all five, synthesize into the final output.

---

### Dimension 1: Team Strength Rating (球队实力评分)

**Goal:** Produce a dynamic, opponent-adjusted strength score for each team.

**Actions:**
1. Do NOT rely on league table position alone — it conflates strength with fixture luck.
2. Calculate or estimate:
   - **Offensive efficiency (xG per match):** Expected goals created per game.
   - **Defensive solidity (xGA per match):** Expected goals conceded per game.
   - **Opponent-adjusted weighting:** If a team's recent good form came against weak opponents, discount it. If poor form came against strong opponents, upgrade it.
3. Convert to a single normalized strength rating (e.g., on a 0–100 scale).

**Key questions to answer:**
- How many goals does this team typically score and concede?
- Have recent opponents been above or below average?
- Is the team's underlying data (xG) aligned with actual results, or is there overperformance/underperformance?

---

### Dimension 2: Historical Pattern Matching (近5万场国际比赛数据映射)

**Goal:** Identify form trends and goal patterns from recent performances.

**Actions:**
1. Analyze last 5–10 matches for each team:
   - Home vs. away performance split (some teams are flat-track bullies at home, frail away).
   - Goal timing distribution: are they fast starters (goals in first 30') or second-half specialists?
   - Average total goals per match (over/under tendency).
2. Search for historical analogs: teams with similar profile, form, and context — what happened in those matches?
3. Identify the "goal path" (球路): is this likely a high-scoring or low-scoring fixture?

**Key questions to answer:**
- Does either team consistently score first? Concede first?
- What is the home/away performance delta?
- What does the goal-timing heatmap look like?

---

### Dimension 3: Squad Value & Structure (全队身价结构)

**Goal:** Compare actual on-pitch quality, accounting for injuries and positional mismatches.

**Actions:**
1. Compare estimated starting XI market values (total and per-position).
2. Identify critical mismatches:
   - Star striker vs. backup center-back = high-value mismatch.
   - Injured key player (e.g., €80M forward out) → effective squad value drops significantly.
3. Assess depth: does either team have impact substitutes who can change the game after 60–70 minutes?

**Key questions to answer:**
- What is the total squad value gap?
- Which positions show the biggest quality differential?
- How do injuries/suspensions affect the effective strength?

---

### Dimension 4: Head-to-Head & Tournament History (交锋与大赛底蕴)

**Goal:** Evaluate historical match-up dynamics and big-game pedigree.

**Actions:**
1. Review the last 5 head-to-head (H2H) meetings:
   - Results, scorelines, xG in those matches.
   - Was there a clear tactical dominance pattern?
2. Check for "bogey team" (克星) dynamics — some teams consistently trouble specific opponents regardless of form.
3. Assess tournament/competition history: does one team have significantly more experience at this level?

**Key questions to answer:**
- Who has dominated the recent H2H?
- Is there a psychological edge (or mental block)?
- How do both teams perform in matches of similar stakes?

---

### Dimension 5: Motivation, Fitness & Context (战意、体能与环境)

**Goal:** Quantify non-technical factors that influence match outcomes.

**Actions:**
1. **Motivation (战意):**
   - Relegation battle? Title decider? Mid-table dead rubber?
   - Derby match? (form goes out the window)
   - Is one team already qualified / on the beach?
2. **Schedule & Fatigue:**
   - Midweek fixture congestion? (一周双赛)
   - Long-distance travel / international break fatigue?
   - Days of rest vs. opponent.
3. **Environment:**
   - Weather forecast: rain (favors defensive/long-ball teams), extreme heat (slows tempo).
   - Pitch condition: artificial turf? (some teams struggle).
   - Home crowd impact: full stadium? away fan ban?

**Key questions to answer:**
- Who needs the result more?
- Which team is fresher?
- Are there environmental factors that favor one style over the other?

---

## Synthesis: Weighted Aggregation

After evaluating all five dimensions, assign weights based on context:

| Dimension | Default Weight | When to Increase |
|-----------|---------------|-------------------|
| Team Strength | 30% | Clear quality gap between sides |
| Form & Patterns | 25% | Recent form is stable and consistent |
| Squad Structure | 20% | Key injuries/suspensions present |
| H2H & History | 15% | Strong historical pattern exists |
| Motivation/Context | 10% | Derby, cup final, or extreme conditions |

Adjust weights when one dimension is disproportionately informative. Explain any deviation from defaults.

---

## Output Format

After analysis, produce the following structured report. **This format is mandatory.**

### 📊 Comprehensive Probability Distribution

Present as percentages summing to 100%:

- **Home Win:** [XX]%
- **Draw:** [XX]%
- **Away Win:** [XX]%

Include a textual description of a probability bar visualization (e.g., "Home win is represented by a dominant green bar occupying roughly half the width, draw is a narrower gray bar, away win is a moderate blue bar").

### ⚽ Most Likely Scores

- **Primary score:** [X:X] — explain reasoning
- **Secondary score:** [X:X] — explain reasoning
- **Score analysis (波胆分析):** 2–3 sentences on why these scorelines are most probable. Reference specific dimensions (e.g., "Dimension 1 shows Team A has high xG but Dimension 2 shows they concede early — hence the 2-1 rather than 2-0").

### ⚠️ Risk Assessment

> *"Probability is not certainty — the ball is round."*

List 3–5 X-factors that could invalidate the prediction:
- Red card / early sending-off
- VAR controversy / penalty decisions
- Unexpected injury during warm-up or early in match
- Weather turning dramatically mid-match
- Tactical surprise (unexpected formation or game plan)

---

## Common Mistakes

| Mistake | Correction |
|---------|------------|
| Relying only on league table position | Always use underlying data (xG, xGA) and opponent-adjust |
| Ignoring home/away split | Some teams are 2x stronger at home; never use aggregate form alone |
| Overweighting H2H from 3+ years ago | Squads and managers change; weight recent H2H more heavily |
| Treating all 1-0 wins as equal | A 1-0 from 0.3 xG is luck; a 1-0 from 3.5 xG is dominance |
| Forgetting motivation asymmetry | A team fighting relegation plays at 110%; a mid-table team at 90% |
| Skipping the risk assessment | Always include X-factors — no prediction is foolproof |

---

## Data Sources

When the user does not provide data, proactively search for:
- Recent match results and xG data (via web search)
- Squad market values and injury news
- H2H records
- League table context and fixture schedule
- Weather forecast for match location

Always cite your data sources in the report.

## Quick Reference

| Step | Dimension | Time Allocation | Key Output |
|------|-----------|----------------|------------|
| 1 | Team Strength | 25% | Adjusted rating (0–100) |
| 2 | Form & Patterns | 25% | Form trend + goal path |
| 3 | Squad Structure | 20% | Effective XI quality gap |
| 4 | H2H & History | 15% | Matchup dynamics |
| 5 | Motivation/Context | 15% | Non-technical modifiers |
| — | Synthesis | — | Probabilities + scores + risk |
