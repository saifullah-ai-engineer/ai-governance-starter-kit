# AI Governance Starter Kit

A small, practical starter kit for teams of 2 to 20 people who want to use AI agents safely without slowing down. It gives you checklists, simple templates, and tiny tools you can run today. No enterprise platform is required.

![Demo](assets/demo.png)

*The demo running locally: it prices three model calls, logs four agent actions, then shows a policy checker allowing one action, asking for approval on another, and blocking a third. The test run at the bottom shows all 31 tests passing.*

## Watch the overview

https://github.com/user-attachments/assets/9823f911-a3ce-49e7-8a0b-2395e6238c23

The 2-minute overview (2:33) walks through the framework, the 30-minute quick start, the templates, and the three tools.

## Who it is for

This kit is for teams of 2 to 20 people: startups, small product teams, and anyone building or using AI agents. It assumes you have a few models, a few agents, and a few data sources, and you want to keep track of them before they grow out of control.

## Demo

The demo runs locally. There is no hosted demo and nothing to install, because the tools use only the Python standard library.

```bash
git clone https://github.com/saifullah-ai-engineer/ai-governance-starter-kit.git
cd ai-governance-starter-kit
python3 tools/demo.py
```

Expected output:

```text
=== ai-governance-starter-kit demo ===

1. Cost estimate for 3 calls: $0.0308 total
   - draft reply        $0.0096
   - classify ticket    $0.0003
   - summarize thread   $0.0210
   Budget $0.10: 30.9% used, within budget: True

2. Logging agent actions...
   Logged 4 actions, total cost $0.0308
   Expensive actions (over $0.005): 2

3. Policy checks...
   - send a reply email       -> allow (allowed by rule for tool 'send_email')
   - write to the ticket file -> needs_approval (tool 'write_file' requires approval)
   - drop the database        -> deny (tool 'delete_database' is on the blocked list)

Demo finished. All three tools ran end to end.
```

The demo uses a temporary directory, so it leaves nothing behind.

## How it works

The kit has three parts that fit together:

1. **Docs** in `docs/` explain the framework in plain language: principles, cost, choice, and control.
2. **Templates** in `templates/` are the paperwork you fill in: an AI inventory, a risk register, an acceptable use policy, a model selection rubric, and an agent runtime checklist.
3. **Tools** in `tools/agov/` are three small Python modules with no dependencies:
   - `cost.py` prices model calls from a built-in table of sample rates and checks the total against a budget. The rates are illustrative defaults, not live provider prices, and you can override them with your own JSON file.
   - `logger.py` appends agent actions to a JSONL audit log, then lets you query and summarize that log.
   - `policy.py` checks an agent action against a JSON policy file and returns allow, needs approval, or deny, with the reason.

Start with the inventory, price the work, log what agents do, and let the policy checker gate the risky actions. Full command examples for each tool are in [tools/README.md](tools/README.md).

## The framework: cost, choice, control

![Diagram of the AI Governance Starter Kit framework: three pillars Cost, Choice, Control, and the five principles beneath them](docs/images/framework.png)

*Designed in HTML and CSS.*

Good AI governance comes down to three questions. Keep them in balance. If you only watch cost, you may pick a weak model. If you only chase new models, your bill and your risk grow. If you only add controls, your team stops shipping.

### Cost

Know what each model call costs, who is spending it, and where it goes. AI is usually billed by the amount of text processed, and agents can make many calls in one task. Set a budget, set an alert before you hit it, and set a hard stop so a runaway agent cannot empty the budget. Use a cheaper model when the job is simple. See [docs/02-cost.md](docs/02-cost.md).

### Choice

No single model is best for every job. Some are better at writing code, some at summarizing, some at quick answers. Give your team a small, approved set of models, test new ones on real tasks before you switch, and keep model names in config files so swapping one does not mean rewriting code. See [docs/03-choice.md](docs/03-choice.md).

### Control

Know what AI you have, who can use it, and what it is allowed to do. List every model, agent, tool, and data source. Give each agent only the access it needs. Require a human to approve actions that change something, such as sending a message, deleting data, or pushing code. Log what agents do so you can check it later. See [docs/04-control.md](docs/04-control.md).

## 30-minute quick start

![Diagram of the 10-step 30-minute quick start](docs/images/quickstart.png)

*Designed in HTML and CSS.*

1. Read [docs/01-principles.md](docs/01-principles.md) and pick one owner for AI governance in your team.
2. List what you have in [templates/ai-inventory.csv](templates/ai-inventory.csv): every model, agent, tool, and data source, plus who owns each one.
3. Run the demo to see the tools work: `python3 tools/demo.py`
4. Estimate one real task with the cost estimator in [tools/agov/](tools/agov/) and write the result next to that agent in your inventory.
5. Open [templates/risk-register.csv](templates/risk-register.csv) and add your top three risks, with an owner and a fix for each.
6. Read [templates/acceptable-use-policy.md](templates/acceptable-use-policy.md), edit it to match your team, and share it with everyone.
7. Score your main model choices with [templates/model-selection-rubric.md](templates/model-selection-rubric.md) and record the winner in config, not in code.
8. Walk through [templates/agent-runtime-checklist.md](templates/agent-runtime-checklist.md) for your most used agent and fix the first gap you find.
9. Check that your agent logs each action with the action logger in [tools/agov/](tools/agov/).
10. Run the policy checker in [tools/agov/](tools/agov/) on a sample agent action, then set a weekly 30-minute review in your calendar.

![Diagram of the weekly governance loop: inventory, assess risk, set policy, log actions, review weekly](docs/images/control-loop.png)

*Designed in HTML and CSS.*

## Tools at a glance

![Diagram of the three tools: cost estimator, action logger, and policy checker, and how they fit together](docs/images/tools.png)

*Designed in HTML and CSS.*

The three tools live in [tools/agov/](tools/agov/) and are covered in [tools/README.md](tools/README.md). Start with the inventory, price the work, log what agents do, and let the policy checker gate the risky actions.

## Setup and usage

You need Python 3 and nothing else. The tools use only the standard library, make no network calls, and need no API keys.

Run each tool from the `tools/` directory:

```bash
cd tools
python3 -m agov.cost --model balanced --input 1200 --output 400 --budget 10
python3 -m agov.logger log audit.jsonl --action '{"agent": "support-bot", "action": "answer", "tool": "search_kb", "cost_usd": 0.005}'
python3 -m agov.logger summary audit.jsonl
python3 -m agov.policy --policy policy.example.json --action '{"tool": "send_email", "cost_usd": 0.02, "data_sensitivity": "internal"}'
```

The policy checker exits with code 0 when an action is allowed and 1 otherwise, so you can use it as a gate in scripts. See [tools/README.md](tools/README.md) for the calls file format, the price table override, and the policy file format.

## Tests

There are 31 tests covering the cost estimator, the action logger, and the policy checker. Run them from the `tools/` directory:

```bash
cd tools
python3 -m unittest discover -s tests -v
```

Verified output ends with:

```text
Ran 31 tests in 0.004s

OK
```

## Repo map

- `README.md`: this file.
- `docs/01-principles.md`: five principles, restated for a small team.
- `docs/02-cost.md`: how to track, limit, and cut AI spend.
- `docs/03-choice.md`: how to pick, test, and swap models.
- `docs/04-control.md`: how to inventory, restrict, guard, and log AI.
- `templates/ai-inventory.csv`: list of your models, agents, tools, and data.
- `templates/risk-register.csv`: list of your risks, owners, and fixes.
- `templates/acceptable-use-policy.md`: a short policy your team can adopt.
- `templates/model-selection-rubric.md`: how to score and compare models.
- `templates/agent-runtime-checklist.md`: checks to run before an agent goes live.
- `tools/agov/`: cost estimator, action logger, and policy checker.
- `tools/demo.py`: a short demo that runs the tools end to end.
- `assets/demo.png`: screenshot of the demo and test run above.

## Attribution

Inspired by "Big Book of AI Governance" by Databricks.

## License

MIT License. See [LICENSE](LICENSE). Use this kit freely. Adapt the templates to your team, keep what works, and drop what does not.
