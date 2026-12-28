# Delivery automation maintenance instructions

Treat the Python/SQLite service as the durable state source. Preserve validation, score overrides, idempotent snapshots, escalation episodes, claim leases and acknowledgement semantics. The deterministic reporting fallback is the default; optional AI may reorder validated facts but must not invent them. Keep live SMTP and Slack disabled in the default export.

Run python -m unittest discover -s tests -v and python scripts/check_workflows.py. Static workflow checks are not an n8n runtime test. Re-import and execute changed flows in an isolated local n8n instance before claiming runtime verification.
