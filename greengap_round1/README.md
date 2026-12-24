# GreenGap
Read-only AI agent that takes one abnormal signal and finds what went wrong, where and why, citing evidence.

**Run** (Python 3, no installs): set `LLM_API_KEY`, `LLM_MODEL`, `LLM_BASE_URL`, then `python agent.py incidents/missing_records`.
Traces and token and tool-call totals are saved in `traces/`.

**Implemented:** LLM tool loop, three read-only tools, check that claims cite retrieved evidence IDs, basic masking, three synthetic sample incidents.

**Limits:** citation IDs are checked, not whether the evidence truly supports the claim. Masking and injection protection are basic. Tools read local files, not live platforms.

**Next:** dependency tracing, metrics tools, hidden-incident testing, Level 2 approval package.

**AI assistance:** initial code and sample incidents were drafted with Claude (Anthropic).
