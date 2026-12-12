# CMIS: Security for AI
copilot/cmi-screening-for-ai
CMIS screens every request **before** an AI model acts on it. Like airport security, it helps keep people safe without treating everyone as a threat.

## How it works

Each request is assessed before it reaches the model:

- **Pass** — routine requests continue to the AI.
- **Stop** — dangerous requests are blocked.
- **Human review** — unclear requests go to a person for a second look.

Most requests pass. Human review is there for the uncertain cases, not as a barrier to ordinary use.

## Built to outlast model changes

Companies will change AI models over time. CMIS screens requests at the point before the AI acts, so its safety role stays the same when the model changes.

**Before, not after. Most pass. People review the unclear cases.**

