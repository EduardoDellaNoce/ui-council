---
name: ui-council
description: Use when the user says "ui council".
license: MIT
metadata:
  harness: claude
  requires: "T3 Code delegation or native subagent tools with an available model"
---

# ui-council

This is a workflow for improving UIs, figures, plots, or other visual objects. tl;dr: use the following independent delegates to review the relevant visuals in a loop:
- GPT-6.3-Astra-high
- Fable-5.2-high (fallback to Opus-5.5-high if Fable is not available, confirm with the user that this is acceptable)

Ask them to rate its appearance (and potential usability, if interactive) in many categories. Use whichever categories the user provides, or choose your own that make sense when not specified. Some examples include: 
- readability;
- clarity; 
- color and accessibility;
- consistency;
- usefulness; 
- visual taste and polish;
- layout and use of space;
- visual hierarchy and grouping;
- labeling and terminology;
- adaptivity to window size;
- workflow efficiency (when interactive);
- feedback and system status (when interactive);
among others.

Provide the delegates initially with context of:
- what these visuals should show and communicate;
- how a user would interact with it, if that's relevant;
- screenshots of the current state;
and let them judge it, also giving a score for each chosen category out of 10. Findings should be reported in two groups: defects and preferences. Get their feedback and make changes. 
For every round after the first, provide fresh delegates:
- new screenshots with before and after images side by side;
- its previous review and the list of changes;
and let them update their opinion. 


Before round 1, fix the set of screenshots. Where applicable also include:
- realistic small and large inputs;
- several window sizes; 
- the key states (when interactive).
Keep the set the same in every round, unless new figures are added or figures are removed after suggestion from the delegates.

Be careful of scope creep. List fixed constraints in the brief for the delegates, and tell them to report findings against them in a separate section without lowering the score. Forward these findings to the user after the process is done.
Only defects become must-fix items. Do not be afraid to push back against preferences.
Before each round, run cheap checks, like for: 
- clipped text;
- overlapping text;
- contrast ratio; 
- colorblind-simulation;
- minimum font size;
among others, and fix them before sending it to the delegates.

You have three stop criteria, whichever happens first:
- You get at least a 9.5/10 in all categories from all delegates in one round (success).
- The lowest score over all categories and all delegates has risen less than 0.5 over the previous 5 rounds (stall).
- You are done with round 20 (out-of-budget).
Do not tell the delegates about these conditions. 
If the process stalled or ran out of budget while still far away from the target (less than 9.0), analyze and report the reason for it. This report should include the score table, the categories that limited the results, findings outside scope, and any other relevant factors.

## Start Delegates

In T3 Code, call `orchestrator_capabilities`. Use `delegate_task` every round to start delegates in parallel. Elsewhere, use the harness's subagent tools.

If T3 tools are not listed, try direct capability calls. Outside T3, use native subagents and keep their ID. 

Reviewers are read-only, work alone, start no subagents, and do not see each other's reviews. 

The agent that applies the changes starts all reviewers itself, as separate delegates, at the end of each round and collects their reviews; a reviewer never starts, waits for, or relays another reviewer.

In a workflow, build the stop path (for example, a stop-flag file checked between rounds) into the script before launch.

A round without a review from every reviewer is incomplete: start the missing reviewers again; do not count the round as finished or failed.

Do not wait idle. When a result arrives, check its findings at once and decide what to fix while the other delegates run. However, do not edit scoped files while a delegate is still in the process of reviewing.