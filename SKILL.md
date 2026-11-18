---
name: ui-council
description: Use when the user says "ui council".
license: MIT
metadata:
  harness: claude
  requires: "T3 Code delegation or native subagent tools with an available model"
---

# ui-council

This is a workflow for improving UIs, figures, plots, or other visual objects. tl;dr: use independent delegates (one GPT-6.1-Sol-xhigh, one Opus-5.5-xhigh) to review the relevant visuals in a loop. 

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
and let them judge it, also giving a score for each chosen category out of 10. Get their feedback and make changes. For every round after the first, provide them new screenshots with the differences showing, and let them update their opinion.
Be careful of scope creep. 

You have two stop criteria, whichever happens first:
- You get at least a 9.5/10 in all categories from all delegates.
- You have gotten at least a 9.0/10 in all categories from all delegates for the previous 5 rounds.
Do not tell the delegates about these goals, only let them review and judge the current status.

## Start Delegates

In T3 Code, call `orchestrator_capabilities`. Use `delegate_task` every round to start delegates in parallel. Elsewhere, use the harness's subagent tools.

If T3 tools are not listed, try direct capability calls. Outside T3, use native subagents and keep their ID. 

Do not wait idle. When a result arrives, check its findings at once and decide what to fix while the other delegates run. However, do not edit scoped files while a delegate is still in the process of reviewing.