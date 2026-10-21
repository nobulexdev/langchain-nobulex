> **Historical, unmaintained package. Do not install for new work.** Nobulex's current focus is [billing accuracy](https://github.com/arian-gogani/nobulex/blob/main/docs/CURRENT-IDEA.md). This LangChain middleware is from an earlier direction. The published 0.1.0 description and this README claimed a tamper resistant record of all actions and EU AI Act readiness. Those claims are withdrawn: a locally controlled hash chain does not establish that every action was logged, prevent the operator from rewriting the chain, or establish compliance. The PyPI release metadata still contains the old wording and needs a separate correction in the PyPI account.

---

# langchain-nobulex

Earlier LangChain middleware experiment with a local hash-linked action log.

The code below is preserved for historical inspection. Its current LangChain compatibility and completeness of tool-call coverage have not been reverified.

## Historical installation, not recommended for new work

```bash
pip install langchain-nobulex
```

## Quick Start

```python
from langchain_nobulex import create_agent, NobulexComplianceMiddleware

agent = create_agent(
    model="gpt-4.1",
    tools=tools,
    middleware=[
        NobulexComplianceMiddleware(
            rules="permit read; forbid transfer where amount > 500; require log_all;"
        )
    ]
)
```

## How It Works

**Define rules** using a simple covenant DSL:

- `permit <action>` — explicitly allow a tool/action
- `forbid <action> [where <condition>]` — block a tool/action, optionally with conditions
- `require <behavior>` — declare required behaviors (e.g., `log_all`)

**The middleware**:

1. Intercepts every tool call from the model
2. Matches it against your covenant rules
3. Blocks forbidden actions before they execute
4. Logs every action (allowed and blocked) in a SHA-256 hash-chained audit trail

**Check internal hash links** in a supplied log:

```python
from langchain_nobulex import verify

log = agent.get_audit_log()
assert verify(log)  # Checks internal consistency of the supplied entries only.
```

## Audit Trail

Every entry in the audit log contains:

| Field | Description |
|-------|-------------|
| `timestamp` | ISO 8601 UTC timestamp |
| `action` | Tool/action name |
| `params` | Tool arguments |
| `allowed` | Whether the action was permitted |
| `matching_rule` | The rule that matched |
| `prev_hash` | SHA-256 hash of the previous entry |
| `hash` | SHA-256 hash of this entry |

Each hash links to the previous entry. `verify()` checks the supplied entries against one another. Without an independently retained checkpoint, the log's operator can replace the whole chain, and missing actions are invisible to this check.

## Earlier compliance claims withdrawn

Version 0.1.0 was described as ready for EU AI Act requirements. No assessment in this repository establishes that. `verify()` checks hash linkage over a supplied log; it does not establish log completeness, independent custody, or regulatory compliance.

## API Reference

### `NobulexComplianceMiddleware(rules: str)`

Main middleware class. Pass a covenant rules string.

- `after_model(response)` — intercepts and filters tool calls
- `wrap_tool_call(tool_call)` — hook for per-execution logging
- `after_agent(state)` — attaches audit log to final agent state
- `get_audit_log()` — returns the full audit trail as a list of dicts
- `get_audit_log_json()` — returns the audit trail as formatted JSON

### `verify(audit_log)`

Independently validates a hash-chained audit log. Returns `True` if intact.

### `create_agent(model, tools, middleware)`

Creates a middleware-aware agent wrapper.

## License

MIT
