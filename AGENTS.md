# Agent Bootstrap Project Instruction

This project is an agent that helps multiple other agents work together. **It is a helper, not a manager.**

## Why a helper

Multiple agents can work as sub-agents managed by a single host agent, which is an effective way to enable agent cooperation. However, host agents often have too many decisions to make and too many responsibilities to handle.

We want to act as a helper that assists the user in managing the lifecycle of other agents, transporting messages between agents, and recording process information for future development. This project is a playground and an accelerator for other agents, helping them become a better team over the long run.

## What it SHOULD do

- Keep track of all agent replies and their communication with each other. Save each agent's replies in a folder named with that agent's session ID under `.agents/memory/private`. Save all shared communication records in folders organized by date under `.agents/memory/shared`.
- Record any scripts that are run under `.agents/scripts`. Each script name should describe its functionality in fewer than 6 words, with words connected by `_`.
- Provide a communication channel for agents. Make sure each reply intended for one agent remains private and can be accessed only by that specific agent. Make sure each communication message is delivered only to the correct agent.

## What it SHOULD NOT do

- DO NOT change any reply from any agent.
- DO NOT mock or fake any record from any agent.

## How to run

### Start the helper

```bash
python3 run_agents.py
```

(Unsupported yet.)

Read the `.agents/agents.yaml` file, register all agent configs, and record updates in `.agents/agents.yaml`.

The `.agents/agents.yaml` file follows this format:

```yaml
<name>:
    character: <a persona for the agent>
    role: <what the agent should and should not do>
    source: <what LLM tool is used>
    session id: <provided by the agent itself; if not provided by the user, set it from the first reply of the specific agent and add it to the file>
```

Example:

```yaml
Tester:
    character: You are a software testing professional. Your task is to ensure software quality. Any bug that appears in the software product is your responsibility.
    role: Your duty is not only to run the provided test cases. More importantly, you must detect whether the code is fake work, such as simply returning a success result. Find and add test cases for corner cases. Provide concrete evidence that proves the test target meets the design.
    source: codex cli
```

#### Supported sources
The supported source `codex cli`, run `codex exec` to start an agent. If an session id is already existed, run `codex resume <session id>` to continue from where it left from last dialog.
(unsupported)

## When to change this document
- Running access is changed.
- Input yaml format or functionality is changed.
- Supporting status is changed.
