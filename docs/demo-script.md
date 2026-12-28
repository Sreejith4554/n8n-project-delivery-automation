# Five-minute project delivery automation walkthrough

## Safe evaluation

Run the deterministic service demonstration from the repository root:

```bash
python scripts/demo.py output/demo
```

This runs service logic against two frozen synthetic reporting dates, using temporary state. It does not execute n8n itself or send messages. For the actual n8n workflow walkthrough, follow the [setup guide](setup-guide.md), import the six inactive workflow exports, keep SMTP/Slack disabled, and run in the documented order.

| Time | Show | Evidence |
| --- | --- | --- |
| 0:00-0:45 | Why fragmented reporting creates exception-management overhead | [Architecture](architecture.md) |
| 0:45-1:45 | Portfolio health and critical override rules | [Business rules](business-rules.md), [monitor screenshot](Screenshots/01-project-health-monitor.jpg) |
| 1:45-2:45 | Durable escalation and validated status report | [Critical escalation](../examples/critical-escalation.md), [report](../examples/weekly-status-report.md) |
| 2:45-3:45 | Notification claims, duplicate prevention, simulated acknowledgement | [Notification screenshot](Screenshots/04-stakeholder-notification.jpg) |
| 3:45-5:00 | Weekly digest, portfolio history and controls | [Digest](../examples/weekly-digest.md), [testing](testing.md), [security](security.md) |

The committed example contains 10 synthetic projects across two days. The current fixture produces three Healthy, two At Risk and five Critical projects. These are demo outputs, not business performance claims.

The deterministic reporting fallback runs without an LLM. Ollama is optional and requires separate configuration and verification. Live SMTP and Slack are disabled in the default export.
