---
source_url: https://metr.org/blog/2026-10-14-control-assessment-proposal/
ingested: 2026-11-29
sha256: 7f9630091b5ac9bfa7deb44d310fa9b954f2dd23007adbcffc0230af00ec3dcc
---
# Source capture: How an assessor could investigate control and monitoring of internal AI agents
METR; October 14, 2026. Assessment proposal, not findings from a completed audit.

METR proposes checking how much internal agent activity is actually monitored, whether an agent could evade or break monitoring, whether monitors catch unwanted behavior, whether flagged incidents reach human reviewers promptly, and what serious behavior might still escape detection. Its proposed tests include comparing activity logs with monitoring logs and following alerts through to human response. This is about high-risk internal systems at AI developers; the questions can inspire a much smaller, human-led review of an ordinary workflow, but the proposal does not demonstrate that any specific monitoring setup succeeds or fails.

Practical translation: a status dashboard is not proof that every relevant action was recorded. In a safe test, trace one harmless draft from start to review: is the attempted action visible, who receives the flag, and can the next action be stopped?
