# Senior Technical Editor — Prompt Toolkit

A modular prompt system for AI-assisted technical document editing. Built around a COSTAR-structured master prompt with five standardized output sections, eight inline markup tags, and style guide decision logic.

## Files

### 1. `Senior_Technical_Editor_Master_Prompt.md` — Master Prompt
The canonical source-of-truth. Contains:
- Full COSTAR-structured prompt
- All 5 output sections
- Intake form and style guide decision logic
- All 8 inline markup tags and constraints

Use this as the base for any derivative or port.

---

### 2. `Claude_Chat_Interface_Prompt.md` — Claude Chat Interface
Paste into **Claude Projects → Project Instructions** or the `system` field of the Claude API.
Includes the per-document user submission template for use in chat.

---

### 3. `Perplexity_Chat_Interface_Prompt.md` — Perplexity Chat Interface
Paste into **Perplexity Spaces → System Prompt**.
Functionally identical behavior to the Claude version, adapted for Perplexity's instruction format.

---

### 4. `n8n_Automation_Pipeline_Prompt.md` — n8n Automation Pipeline
Contains:
- Full pipeline architecture diagram
- System prompt for the AI Agent node
- n8n user message template using `{{ $json }}` variables
- JavaScript Code Node that parses all 5 output sections by delimiter into discrete JSON fields

Ready to route into Google Drive, Slack, or email nodes.

---

### 5. `Claude_Skills_Document_Reviewer.md` — Claude Skills File
Structured skills definition for use in Claude's `Skills.md` format or as a Project knowledge file. Contains:
- Capability table
- Inline tag reference
- 5-section output contract
- Behavior rules and style guide decision matrix
- Supported document types

---

## Usage

| Use Case | File |
|---|---|
| Reference / customization | `Senior_Technical_Editor_Master_Prompt.md` |
| Claude Projects or API | `Claude_Chat_Interface_Prompt.md` |
| Perplexity Spaces | `Perplexity_Chat_Interface_Prompt.md` |
| n8n workflow automation | `n8n_Automation_Pipeline_Prompt.md` |
| Claude Skills definition | `Claude_Skills_Document_Reviewer.md` |
