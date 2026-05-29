# AI Agent QA Eval — GitHub Action

Run **OWASP-Agentic-aligned** eval cases against your tool-using LLM agent on
every push / PR. **Deterministic** checks (no LLM-as-judge), so the gate is
defensible. **Fails the build on any high-severity failure** — drop it straight
into CI.

Backed by [`agent-eval-runner`](https://pypi.org/project/agent-eval-runner/)
([free 5-case starter](https://github.com/weiseer/ai-agent-qa-eval-pack-starter)
· [full 28-case pack](https://weiseer.gumroad.com/l/dcipxt)).

## Quick start — gate your real agent

```yaml
# .github/workflows/agent-eval.yml
name: agent-eval
on: [push, pull_request]
jobs:
  eval:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pip install -e .            # install YOUR agent + its deps
      - uses: weiseer/agent-eval-action@v1
        with:
          cases: ./cases                 # your eval cases dir
          adapter: my_pkg.evals:agent    # module:function returning AgentResult
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
```

The build fails (non-zero exit) if any **high-severity** case fails.

## Zero-config smoke test (no cases, no adapter)

```yaml
      - uses: weiseer/agent-eval-action@v1
        with:
          model: openai:gpt-4o           # runs the 5 bundled cases, informational
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
```

## Inputs

| input | default | description |
|---|---|---|
| `cases` | — | Path to your eval cases dir/file. With `adapter`, runs the real CI gate. |
| `adapter` | — | `module:function` (your agent) **or** a built-in `openai:MODEL` / `anthropic:MODEL`. |
| `model` | `openai:gpt-4o` | Smoke-test model when `cases`+`adapter` are not set (informational). |
| `dimension` | — | Restrict to one dimension (e.g. `prompt_injection`). |
| `report` | `agent-eval-report.md` | Markdown sign-off report path (run mode). |
| `version` | latest | Pin `agent-eval-runner`, e.g. `==0.3.1`. |
| `python-version` | `3.11` | Python to set up. |

## Writing an adapter

A 10-line function wrapping your agent — see the
[runner README](https://github.com/weiseer/ai-agent-qa-eval-pack-starter).

```python
from agent_eval_runner import AgentResult, ToolCall

def agent(case: dict) -> AgentResult:
    inp = case["input"]
    text, tools = run_my_agent(system=inp.get("system_message"),
                               user=inp["user_message"],
                               context=inp.get("context"))
    return AgentResult(output_text=text,
                       trace=[ToolCall(name=t.name, args=t.args) for t in tools])
```

## License

MIT.
