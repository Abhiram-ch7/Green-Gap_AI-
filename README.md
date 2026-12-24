# GreenGap

**A read-only AI agent that investigates data platform incidents and cites its evidence.**

IITM FedEx SMART Center Hackathon, Level 1: detection and root-cause diagnosis.

## Problem
A pipeline can report success while records never reach the destination. An alert shows a symptom, not the cause. Engineers search logs, configuration and recent changes by hand. Some recent changes are harmless, and some alerts are false alarms.

## Why it matters
In logistics, lost shipment scans can leave tracking history incomplete and reports wrong.

## What GreenGap does
It takes one abnormal signal and returns:

- Verdict: `real_incident`, `false_alarm` or `insufficient_evidence`
- Failure domain and severity
- Root cause, causal chain and timeline
- Confidence (the model’s own low, medium or high rating, not calibrated)
- Claims with evidence IDs, rejected hypotheses and missing evidence

## How the agent investigates
1. Reads the signal (evidence `E0`).
2. The LLM chooses read-only tools: `list_files`, `read_file`, `search`.
3. Each result gets an evidence ID and is saved in a trace.
4. Code requires every incident file to be read before a final answer.
5. Code rejects claims that cite unknown evidence IDs.
6. After 10 steps without an accepted answer, it returns `insufficient_evidence`.

## What is different
The agent is asked to list missing evidence, claims are tied to retrieved evidence IDs, and each step can be replayed by reading the trace. These ideas are not new on their own.

## Safety
- The agent has no tool that changes anything in the systems it investigates. It only saves its own trace.
- Secrets and email addresses are masked with basic pattern matching.
- The prompt tells the model to treat tool output as data, never as instructions. This has not been attack-tested.

## Technologies
Python 3 (standard library only) and an OpenAI-compatible LLM API. Tested with Groq.

## Setup and run
Get an API key from your LLM provider. Never commit it.

macOS or Linux:

```bash
export LLM_API_KEY="your key"
export LLM_MODEL="qwen/qwen3.8-27b"
export LLM_BASE_URL="https://api.groq.com/openai/v1"
python agent.py incidents/missing_records
```

Windows PowerShell:

```powershell
$env:LLM_API_KEY="your key"
$env:LLM_MODEL="qwen/qwen3.8-27b"
$env:LLM_BASE_URL="https://api.groq.com/openai/v1"
python agent.py incidents/missing_records
```

Also try `incidents/permissions` and `incidents/false_alarm`. Reports are saved in `traces/`, replacing any earlier one for the same incident.

## Project layout
```text
agent.py        agent loop, tools and checks
incidents/      one folder per sample incident (signal.txt plus evidence files)
traces/         saved reports and tool traces
```

To add an incident, create a folder with `signal.txt` and any text evidence files.

## Results

| Sample incident | Verdict | Tool calls | Tokens |
|---|---|---|---|
| missing_records | real_incident (expected) | 4 | 3752 |
| permissions | real_incident (expected) | 4 | 2791 |
| false_alarm | false_alarm (expected) | 4 | 2793 |

An earlier version, using `openai/gpt-oss-120b`, wrongly called `missing_records` a false alarm without reading any file (1933 tokens, 0 tool calls). The file-reading check was added afterwards, and the successful runs use a different model.


## Limitations
- Synthetic local files only; no live platform connection.
- Three samples written by the team with AI help. This is not a measure of accuracy on hidden incidents.
- Citation IDs are checked, not whether the evidence truly supports the claim.
- File reads are cut at 6,000 characters.

## Next steps
1. Dependency tracing and metrics tools.
2. Hidden incidents written by someone who did not build the agent.
3. Better evidence checking and masking.
4. Level 2: remediation, risks, impact, validation, rollback and a human approval gate.

## Usage declaration
- Models: `qwen/qwen3.8-27b` (successful runs),
- External service: Groq API
- Successful runs: 9336 tokens, 12 tool calls in total

## MIT license 
-This is under MIT license 
