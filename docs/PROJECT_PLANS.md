# Project plans

Open **Orchestrator → Project plans → New project**. Add steps in dependency order and select an active agent for each. Every checked predecessor contributes its output to that step. Uncheck all predecessors for independent work. The default allows two simultaneous agents. Existing account and agent concurrency limits still apply.

For example, assign a writer a draft and a researcher a separate outline. Uncheck step 1 on the research step. Add an editor who depends on both. Choose another agent to check the edit, or require your own approval. Open each row to inspect the prompt, output, review evidence and run history.

## Automatic assignment

Enable routing under **Models → Local AI** and configure a text task rule. When creating a plan, choose the task type for a step. Balanced prefers idle agents in rule order. Reliability uses recent run outcomes. Lowest estimated cost uses reported average run cost and treats local inference as zero provider spend. Local limits the choice to local agents. The reviewer and any route requiring separate approval are excluded.

Assignment happens when you create the plan. Check the selected agent before changing its provider settings. Historical costs vary with prompt length and model. They cannot predict remaining subscription usage.

## Results and controls

- A successful run needs usable text. Optional required fields enforce a JSON object with nonempty top-level values. A separate reviewer agent must return a boolean approval and written evidence. A model verdict is advisory evidence, not a build, file inspection or fact check. Human approval can be required as well.
- **Retry step** creates another run for the selected step. Earlier accepted outputs are reused. If a reviewer rejected the draft, their feedback is passed to the next attempt unless you supply other instructions. Keep results under 32,000 characters and combined predecessor data under 48,000 characters.
- **Pause new steps** lets submitted work finish. **Cancel project** asks the daemon to stop queued and running work. The token threshold gates new dispatch after completed runs report usage. Estimates may be partial. This does not measure subscription allowances or impose a hard spending limit.
- The daemon retains the plan, outputs and run IDs in SQLite and follows checkpoint successors. Project runs use the restricted JunctionBox tool path. Choose providers appropriate for the input data. CLI providers can have native capabilities outside JunctionBox's MCP controls.

## Reusing an agent's work

Expand a completed step and click **Save lesson**. Edit the suggested excerpt into a short reusable procedure before saving. This creates an approved memory scoped to that agent. Under **Memory**, enable injection if you want matching notes considered in later projects. Existing relevance and context limits apply. Leave credentials and private project details out of reusable notes. Delete obsolete entries in Memory.

## Deployment

Update backend, daemon and frontend together. Back up the database and plugin directory before the maintenance window. Start the updated API to apply migrations through 183 before starting the updated daemon. Install the matching Video Studio package while production is idle. Check the plugin with `python3 scripts/check-video-studio.py` and verify a short two-step plan with an approval gate before starting long productions.

The authenticated project API uses `GET /api/work-plans` for the latest 100 summaries, `POST /api/work-plans` to create, and `GET` or `POST /api/work-plans/{id}` to read or control a project. Plans are stored separately from conversations. The regular run queue handles all inference.
