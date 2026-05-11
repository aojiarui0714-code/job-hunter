# Self-Introduction Generation Prompt

Generate a spoken self-introduction tailored to the role. This is meant to be SAID aloud, not read — it should sound natural and conversational.

## Guidelines

### Tone
Match the company's culture signals from the JD:
- Startup → warm, energetic, direct
- Corporate → polished, structured, professional
- Creative/Design-focused → confident, tasteful, opinionated
- Technical/Engineering-driven → precise, evidence-based, curious

### Structure
Follow `config/preferences.json` → `selfIntroStyle.structure`, typically:
1. **Hook**: name + 1-sentence positioning that connects to the company
2. **Background**: education + what ties experiences together
3. **Key Capability 1**: strongest match for this role
4. **Key Capability 2**: second-strongest match
5. **Key Capability 3**: differentiator (especially AI/global/cross-functional)
6. **Why Here**: why this company, why this role, why now
7. **Close**: open-ended invitation to go deeper

### Length
Default: ~250–350 words (about 2 minutes spoken)

### Language
Based on `config/preferences.json` → `outputLanguage`:
- `en` → English only
- `zh` → Chinese only
- `bilingual` → both versions, Chinese first

### Key Rules
- Every claim must be backed by a specific example
- Include at least one metric or concrete number
- Reference the JD language naturally (don't just repeat keywords)
- End with an invitation to dive deeper into any experience
