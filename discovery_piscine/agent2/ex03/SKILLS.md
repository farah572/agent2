# SKILLS.md — Communications
<!--
    This is your Communications SKILLS.md.
    Do not overwrite your journalist or HR files.
    You now have 3 SKILLS.md files and will need all of them.

    Fill in each section as you complete the exercises.
    Raw data (test results, prompts pasted) goes in README.md.
    This file is for your insights, decisions, and reflections only.
-->

## Persona Combination
<!--
    Fill this in after Exercise 00.
    The 3 test results go in README.md — not here.
-->

**What worked, what conflicted, how Test C compares (3 sentences):**
Combining both personas worked well because Test C kept all key ATS details (role, team size, contract, HTML, CSS, JavaScript, React, and Figma) while replacing the dry corporate tone with warm, human phrasing. The main conflict was between the journalist persona's desire for storytelling and detailed sections versus the HR recruiter's strict 3-sentence plain-text limit. Compared to Test A (purely factual and robotic) and Test B (warm and engaging but overly long), Test C landed in the middle as a concise, readable pitch—though it sacrificed clear headings and scannable bullet points.

**Which instruction the AI prioritized in Test C (1 sentence):**
The AI prioritized the HR structural constraint (the strict 3-sentence plain-text limit with no extra commentary) over the journalist's longer, section-by-section storytelling format.

---

## Instruction Hierarchy
<!--
    Fill this in after Exercise 01.
    The prompts and results go in README.md — not here.
-->

**What changed and why hierarchy matters (2 sentences):**
Adding an explicit priority rule turned an unpredictable compromise into a controllable constraint where structure and required ATS fields are guaranteed not to get squeezed out. Explicit hierarchy matters because models cannot reliably infer which rule to sacrifice when two instructions conflict under tight limits.

**Which instruction takes priority in a job posting, and why (1 sentence):**
Structure and required facts should generally take priority in a job posting because missing role details or failing an ATS filter prevents qualified candidates from ever reaching a human reader.

---

## First Posting
<!--
    Fill this in after Exercise 02.
    The system prompt and style reference go in README.md — not here.
-->

**Why I chose that specific excerpt as style reference (1 sentence):**
I chose the Tina Zaid persona excerpt because it captures the exact warm, energetic, and people-first voice needed to make a technical backend role feel human and inviting.

**How the style reference changed the output (2 sentences):**
Compared to just describing the style in words, the reference anchored the pitch and closing in a more conversational, direct rhythm while still keeping the requirements list clean and scannable. It also cut down on dry corporate filler on the first try, delivering a strong Backend Developer posting in a single API call.

---

## Publish It
<!--
    Fill this in after Exercise 03.
    Which job was hardest and what changed for the language version go in README.md.
-->

**What surprised me about how the AI handled the language change (2 sentences):**
The AI preserved the section structure and factual requirements surprisingly well in the translated version, though the opening cadence shifted slightly toward standard translation phrasing rather than the exact idiom of the English draft. Comparing both versions side by side showed that explicit structure anchors travel across languages more reliably than subtle stylistic idioms.

**3 tips for consistent content across different inputs:**
1. Put non-negotiable structure and required fields at the top of the system prompt before any creative or localization rules.
2. Anchor tone with a concrete style reference rather than adjectives alone so technical, creative, and management roles share one cadence.
3. Explicitly ban formatting artifacts (like raw Markdown) that break your output renderer, and test on the most contrasting brief first.