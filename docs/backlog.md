# Backlog

Open harness work. Each item has an issue labelled `backlog`; the issue is the source of truth, this page is the index. Remove a line when its issue closes.

| Item | Issue | Workaround today |
|---|---|---|
| Shared runner: retry the handoff artifact download. `wait-artifact.sh` gives up on the first failed download when an artifact is listed a moment before its upload is finalised, so the run job fails at "Wait for the bundle" and the task is blocked without running. | [#121](https://github.com/shah21/agent-harness/issues/121) | Remove `agent:blocked`, add `agent`, run the runner again. |
