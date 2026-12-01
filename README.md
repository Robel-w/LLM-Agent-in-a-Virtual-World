# LLM Agent in a Virtual World

An intern-challenge project: a small **agent harness** that connects a language model to a 2D grid world. Each turn, the agent receives a structured observation, replies with a JSON action, and gets feedback on the result as it works through an escape-room task.

It works with the OpenAI and Anthropic APIs, and includes a scripted mock agent that runs without an API key.

## Contents

- [Features](#features)
- [Quick start](#quick-start)
- [Usage](#usage)
- [The world](#the-world)
- [How it works](#how-it-works)
- [Observations](#observations)
- [Actions](#actions)
- [Run logs](#run-logs)
- [Project structure](#project-structure)
- [Design choices](#design-choices)
- [Extending the project](#extending-the-project)
- [Known limitations](#known-limitations)

## Features

- 2D grid world with walls, a key, a note, a locked door, and an exit
- Partial observations: adjacent cells plus objects within a short range
- JSON actions that are parsed and validated before they reach the world
- Feedback loop that reports each result, including invalid replies, on the next turn
- Swappable decision backends: OpenAI, Anthropic, or a scripted mock
- ASCII map in the terminal and structured JSON run logs

## Quick start

You need Python 3 and `pip`. The mock demo was checked with Python 3.13.

### 1. Install

```bash
git clone https://github.com/Robel-w/LLM-Agent-in-a-Virtual-World.git
cd LLM-Agent-in-a-Virtual-World/LLM

python -m venv .venv
source .venv/bin/activate       # macOS/Linux
# .venv\Scripts\activate        # Windows

pip install -r requirements.txt
```

Run all the commands below from the `LLM/` directory.

### 2. Run the mock demo (no API key)

```bash
python main.py --mock
```

The mock agent follows a precomputed route through the same loop, action parser, and world that an LLM uses. It completes the task in 19 steps.

It is a test of the harness, not of reasoning: it plans with the full map, has the key and door positions hard-coded, and ignores the observations.

### 3. Run with an LLM

Copy the example file to `.env`:

```bash
cp .env.example .env            # macOS/Linux
# copy .env.example .env        # Windows
```

Then fill in **one** API key:

```env
OPENAI_API_KEY=your-openai-key
# or
ANTHROPIC_API_KEY=your-anthropic-key
```

Then run:

```bash
python main.py
```

`.env` is listed in `.gitignore`. Never commit it.

#### Environment variables

| Variable | Purpose | Default |
|----------|---------|---------|
| `OPENAI_API_KEY` | OpenAI credentials | none |
| `ANTHROPIC_API_KEY` | Anthropic credentials | none |
| `LLM_PROVIDER` | `openai` or `anthropic` | Detected from the keys. OpenAI wins if both are set |
| `LLM_MODEL` | Model name for the chosen provider | `gpt-4o-mini` (OpenAI), `claude-haiku-4-5-20251001` (Anthropic) |

Both providers are called with a temperature of 0.2. Anthropic replies are limited to 512 tokens. If you change `LLM_MODEL`, check that the model accepts these settings. For example, [Claude Haiku 5.5 does not accept `temperature`](https://platform.claude.com/docs/en/models/haiku-5-5/migration-guide).

## Usage

```bash
python main.py [--mock] [-v] [--log PATH] [--max-steps N]
```

| Option | Description |
|--------|-------------|
| `--mock` | Use the scripted agent |
| `-v`, `--verbose` | Print each observation, raw reply, and result (replaces the per-step map) |
| `--log PATH` | Save the JSON run log to `PATH` |
| `--max-steps N` | Set the step budget (default: 40) |

Examples:

```bash
python main.py -v
python main.py --log runs/run1.json
python main.py --mock --max-steps 5     # ends in a timeout
```

Without `--log`, a normal run saves to `examples/last_run.json`, overwriting the previous one. A verbose run saves a log only if you pass `--log`.

A completed episode exits with code `0` if the agent reaches the exit and `1` if it runs out of steps.

## The world

**Goal given to the agent:** *Find the golden key, unlock the exit door, and step onto the exit tile.*

The world is a 10×8 grid. The agent starts at `(1, 3)`, facing east. Coordinates are `(x, y)`, with `(0, 0)` in the top-left corner.

```text
##########
#...#..#.#
#.?.#..#.#
#>..#..DE#
#......#.#
#.k....#.#
#......#.#
##########
```

| Symbol | Meaning |
|--------|---------|
| `^` `>` `v` `<` | Agent and the direction it faces |
| `#` | Wall |
| `.` | Floor |
| `k` | Golden key, at `(2, 5)` |
| `?` | Crumpled note, at `(2, 2)` |
| `D` / `d` | Locked / open door, at `(7, 3)` |
| `E` | Exit, at `(8, 3)` |

The door is the only way to the exit. The agent has to collect the key, pass below the interior wall, unlock the door while facing it, and walk to the exit.

### Sample run (mock agent)

| Steps | What happens |
|-------|--------------|
| 1–4 | Walks to the key |
| 5 | Picks up the key |
| 6–16 | Goes around the interior wall to the door |
| 17 | Unlocks the door |
| 18–19 | Walks through to the exit |

See the [text summary](LLM/examples/sample_run.txt) or the [full JSON log](LLM/examples/sample_run.json).

## How it works

```text
          ┌────────────────────────────────────────────┐
          ▼                                            │
   World state ──► Observation ──► Agent ──► JSON reply│
                    (harness)    (LLM/mock)      │     │
                                                 ▼     │
                                          Parse + validate
                                                 │     │
                                                 ▼     │
                                      Apply action ────┘
                                      (result becomes feedback)
```

1. The harness builds an observation from the world state.
2. It sends the agent two strings: a system prompt with the action rules, and the observation as text.
3. It extracts the JSON from the reply and validates it.
4. A valid action is applied to the world. An invalid reply changes nothing except the step count, and the error becomes the next turn's feedback.
5. The episode ends when the agent reaches the exit or uses up its step budget.

Each model call is independent. No conversation history is sent, so the only record of the previous turn is its result message.

## Observations

The harness builds a structured observation, then renders part of it as text for the model.

| Information | Details |
|-------------|---------|
| Goal and step count | Steps used and the step budget |
| Agent state | Position, facing direction, and inventory |
| Local view | The current cell, the cell ahead, and the two side cells |
| Nearby objects | Name, type, and position of objects within Manhattan distance 3, including objects behind walls |
| Last result | Feedback from the previous turn |

Example of the text sent on the first turn:

```text
GOAL: Find the golden key, unlock the exit door, and step onto the exit tile.
STEP: 0 / 40

Position: (1, 3)  Facing: east
Inventory: (empty)

What you see nearby:
  (1,3) floor
  (2,3) floor
  (1,2) floor
  (1,4) floor

Known objects in range:
  - crumpled note [readable] at (2,2), distance 2
  - golden key [item] at (2,5), distance 3

Last result: You awaken in a dim corridor. Find the key and reach the exit.

Respond with JSON only:
{"thought": "brief reasoning", "action": "<name>", ...optional fields}
```

The JSON log also stores object IDs, item descriptions, and the list of available actions. These are not in the observation text. The IDs `golden_key` and `exit_door` reach the model as examples in the system prompt.

## Actions

| Action | Extra fields | Effect |
|--------|--------------|--------|
| `move` | none | Step one tile forward |
| `turn` | `direction`: `left` or `right` (required) | Rotate in place |
| `pick_up` | none | Take the item on the current tile |
| `use` | `item_id` (required), `target_id` (optional) | Use a carried item on what is directly in front; if `target_id` is given, it must match |
| `examine` | none | Describe the current tile or the object on it |
| `read` | none | Read the text on the current tile |
| `wait` | none | Do nothing |

The model is asked to reply with one JSON object:

```json
{"thought": "The path ahead is clear.", "action": "move"}
```

```json
{"thought": "Unlock the door.", "action": "use", "item_id": "golden_key", "target_id": "exit_door"}
```

The parser accepts JSON wrapped in Markdown code fences or surrounded by extra text. It rejects replies with no JSON object, malformed JSON, unknown actions, or missing required fields. A rejected reply uses up one step.

Validation checks the shape of an action. The world then decides whether it succeeds; for example, moving into a wall is valid JSON but fails.

## Run logs

A log has this overall shape (shortened):

```json
{
  "goal": "Find the golden key, ...",
  "success": true,
  "termination_reason": "goal_complete",
  "steps": [
    {
      "step": 1,
      "observation": {},
      "thought": "...",
      "action": {"action": "move"},
      "raw_response": "...",
      "result": "You move forward to (2, 3).",
      "success": true,
      "goal_complete": false
    }
  ]
}
```

`termination_reason` is `goal_complete` or `max_steps`. For an invalid reply, the step records `parse_error` and has no `thought`, `action`, `success`, or `goal_complete` fields.

## Project structure

```text
LLM-Agent-in-a-Virtual-World/
└── LLM/
    ├── .env.example         # Template for API keys
    ├── main.py              # Command-line entry point and ASCII map
    ├── requirements.txt
    ├── world/               # Simulation
    │   ├── entities.py      # Data types and the escape-room map
    │   └── environment.py   # Action rules and end conditions
    ├── harness/             # Agent–world interface
    │   ├── observations.py  # Observation building and text rendering
    │   ├── actions.py       # System prompt, parsing, and validation
    │   └── loop.py          # Episode loop and log saving
    ├── agent/               # Decision backends
    │   ├── llm_agent.py     # OpenAI and Anthropic
    │   └── mock_agent.py    # Scripted agent
    └── examples/            # Recorded runs
```

## Design choices

- **A 2D grid** keeps the world simple, so the focus stays on observation design, action validation, and the feedback loop.
- **Partial observations** avoid handing the model the whole map, so it has to explore.
- **Structured JSON actions** are easier to parse and validate than free-text commands, and allow specific error messages.
- **Result feedback on every turn** tells the model when a move was blocked or a reply was invalid.
- **Separate `world/`, `harness/`, and `agent/` packages** keep the simulation, interface, and decision logic apart.

## Extending the project

**Add an agent.** A backend is any function that takes the two prompts and returns the reply as a string:

```python
def decide(system_prompt: str, user_prompt: str) -> str:
    return '{"thought": "Wait one turn.", "action": "wait"}'
```

Pass it to `run_episode(state, decide)`. To make it selectable from the command line, update `main.py`.

**Change the map.** Edit `build_escape_room()` in `world/entities.py`. Also update the hard-coded positions in `agent/mock_agent.py`.

**Add an action.** Update:

1. `VALID_ACTIONS`, the system prompt, and validation in `harness/actions.py`
2. `apply_action()` in `world/environment.py`
3. `available_actions` in `harness/observations.py`

## Known limitations

- **No memory between turns.** The model cannot recall earlier observations or text it read before the previous turn.
- **No API error handling in the harness.** An error that the provider SDK does not recover from stops the run before the log is saved.
- **No automated tests.** The mock demo covers only the scripted route.
