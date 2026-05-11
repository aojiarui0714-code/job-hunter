# Experience Matching Prompt

Map the user's profile to the JD requirements. For each requirement, find the closest matching experience.

## Matching Logic

### Match Strength
- **★★★ Strong Direct Match**: the user has done exactly this before, in a similar context
- **★★ Moderate Transferable Match**: different context, but same underlying skill or methodology
- **★ Weak Indirect Match**: adjacent experience that could be framed as relevant
- **— Gap**: no clear match — identify as a potential weakness to address

### Match Categories
For each match, label the type:
- **Direct**: same function, same industry (e.g., Sephora brand marketing → DTC brand role)
- **Transferable**: different context, transferable skill (e.g., B2B product management → consumer product thinking)
- **Differentiator**: something the user has that most candidates won't (e.g., AI agent building for a marketing role)
- **Cultural Fit**: aligns with company values or ways of working (e.g., cross-cultural experience for global company)

## Output Format

Present as a table:

| JD Requirement | Matching Experience | Strength | Notes |
|---------------|-------------------|----------|-------|
| [requirement] | [experience name + brief context] | ★★★ | [why this matches and how to frame it] |

After the table, add:

### Top 3 Experiences to Highlight
Ranked by relevance to THIS specific role:
1. [Experience] — [why it's #1]
2. [Experience] — [why it's #2]
3. [Experience] — [why it's #3]

### Gaps & Mitigations
For each — gap:
- What's missing
- How to frame it honestly
- Whether any side project or coursework partially addresses it
