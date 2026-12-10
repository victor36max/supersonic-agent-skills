# Queued work

1. Use the requested role from `list_tasks`. If the role is ambiguous, ask. Generate a distinct `run_id` for this execution and call `claim_next({role, run_id})` only when asked to take work.
2. On `claimed`, keep the private lease ID, task ID and expiry; call `resume_task({task_id})`. Read the checkpoint and relevant evidence before working. On `blocked`, inspect prerequisite IDs and report them rather than removing dependencies. On `empty`, report that there is no eligible task.
3. If explicitly asked to wait, agree on a time limit and retry with a delay and backoff. **There is no role-queue subscription.** A compatible client may subscribe to a known task or document for change notifications; the notification means “reread this item,” not “new work assigned.”
4. Use the same credential, run ID, task ID and lease ID for `renew`, `checkpoint` and `handoff`. Renew before expiry; writing a checkpoint does not renew a lease. Save a checkpoint at recoverable boundaries: what changed, where the work is saved, what was verified and what remains.
5. To hand off, call `handoff` with those identifiers, a final checkpoint, and the next project role and stage. Use a claimable stage for review or a completed stage for finished work. Report the task, destination and evidence after success.

**Recovery:** After a disconnect or ambiguous response, reread task history before retrying a write. On `stale_lease`, stop acting as owner. A fresh run can resume from a task ID but needs a valid claim before acting as its worker. If you have a cursor from `resume_task`, use `catch_up({task_id, cursor})` for changes; on `cursor_reset_required`, resume again. A cursor records what you have seen, not who owns the work.
