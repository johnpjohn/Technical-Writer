Deliverables
1. Master Prompt — Senior_Technical_Editor_Master_Prompt.md
The canonical reference file. Contains the full COSTAR-structured prompt with all 5 output sections, the intake form, style guide decision logic, all 8 inline markup tags, and constraints. Use this as the source-of-truth for any derivative.

2. Claude Chat Interface — Claude_Chat_Interface_Prompt.md
Paste directly into Claude Projects → Project Instructions or the system field of the Claude API. Includes the user submission template to paste in chat per document.

3. Perplexity Chat Interface — Perplexity_Chat_Interface_Prompt.md
Paste into Perplexity Spaces → System Prompt. Functionally identical behavior to Claude version, adapted for Perplexity's instruction format.

4. n8n Automation Pipeline — n8n_Automation_Pipeline_Prompt.md
Contains the full pipeline architecture diagram, the system prompt for the AI Agent node, the n8n user message template using {{ $json }} variables, and a JavaScript Code Node that parses all 5 output sections by delimiter into discrete JSON fields — ready to route into Google Drive, Slack, or email nodes.

5. Claude Skills File — Claude_Skills_Document_Reviewer.md
A structured skills definition for use in Claude's Skills.md format or as a Project knowledge file. Contains the capability table, inline tag reference, 5-section output contract, behavior rules, style guide decision matrix, and supported document types.

What Is Consistent Across All Files
Feature	Implemented
Document type — user input			All 5 files
Target audience — user input			All 5 files
Style guide auto-select + declaration		All 5 files
Terminology mismatch flagging			All 5 files
Language + structure review			All 5 files
Audience alignment adjustment			All 5 files
All 8 inline markup tags			All 5 files
5 output sections				All 5 files
Writer's Pattern Report (Section 5)		All 5 files
No word limit					All 5 files



