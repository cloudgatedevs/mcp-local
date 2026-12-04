---
name: cloudgate-build-agents
description: Create or configure Cloudgate AI agents, their instructions, tool access, attachments and scheduled tasks. Use for Cloudgate agents, not OpenAPI Import API jobs or merely starting a chat with an existing agent.
---

# Building Agents

Read [platform operations](../cloudgate-build/references/platform-operations.md).
Discover the `ai_agents` feature. Read schemas for available operations such as
`agents.types`, `agents.list` and `agents.get` before inspecting types and existing agents.
An Import API "agent" is a different resource and uses the import workflow instead.

## Define the useful behavior

Resolve the agent's job, intended users, evidence/data sources, allowed actions and
expected output. Ask only for missing choices that affect its behavior or permissions.
Write instructions covering the job, relevant Cloudgate resources, action boundaries,
output and what to do when evidence or access is missing. Do not embed credentials.

Choose a real type key from the catalog and inspect its defaults: instructions,
tools, MCP groups, avatar and scheduled tasks. Use a supported avatar key/color or
the type's existing avatar; do not invent an image URL. Preserve the current model
unless the request requires changing it and the supported model is known.

## Configure the requested scope

- Inspect an existing agent before updating. Preserve unrelated instructions,
  attachments, conversation membership, status and tool settings.
- Set `enableTools` and supported MCP groups deliberately. A read/reporting agent
  does not need broad mutation or sensitive-log access. Do not expand permissions
  merely because a tool call is denied; follow existing access-grant requirements.
- On creation, omitted `scheduledTasks` can seed the selected type's recurring jobs.
  If recurrence was not requested, explicitly use `scheduledTasks: []`. Do not
  silently activate default daily reports while creating an on-demand agent.
- For requested recurrence, discover `agents.tasks` and `agents.task_set`. Resolve
  the user's timezone, cadence, environment and target resources. Fields such as
  `timeOfDayUtcMinutes` are UTC, so show the local schedule and verify the returned
  next-run time. Use task-specific operations for task edits; do not assume an agent
  metadata update reconciles a scheduled-task list.
- Link only the requested source/workflow using the relevant discovered attachment
  operation and actual IDs. Preserve unrelated bindings and conversation members.

## Verify the agent

Re-read the agent, attachments and tasks after saving. For an authorized test, inspect
the schema for `agents.chat` or `agents.task_run`; these execute work and are not
read-only previews. Use a bounded representative prompt, inspect the result/insights,
and verify it used the intended evidence and stayed within its allowed actions.
Do not approve suggested actions or enable notifications just to complete a test.

Return the agent's identity, purpose, configured tools and schedule, plus what was
actually exercised. An agent saved successfully has not necessarily run successfully.
For alert thresholds and delivery settings, use
[Monitoring and Alerts](../cloudgate-monitoring-alerts/SKILL.md).
