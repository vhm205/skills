# Optional OMP project workflow policy

Apply this only when the request asks you to inspect, modify, or verify this project's files. For ordinary conversation, brainstorming, and read-only investigation, do not start the kit verifier or run implementation checks. This policy is advisory; use the project's permissions and approval prompts as the actual safety boundary.

## Select by task, not by a fixed route

- Read-only request: inspect only the evidence needed to answer. Do not run the verifier, edit files, or start a build just to satisfy this policy.
- Small implementation: use the kit's Small path; make the minimal edit, run the narrowest relevant check, then self-review.
- Normal or Large implementation: follow the existing `.aiek/core/WORKFLOW.md` and the active adapter. Use its single planning source, required verification, and review gates. Do not create another plan or run a full suite after every turn.
- Ambiguous or risky work: classify using `.aiek/core/classification.md`; move up a lane when uncertain. Do not change the model, provider, router, fallback, or permission mode automatically. Keep a strong suitable route stable for difficult execution unless the operator chooses otherwise.

Use native `lsp` for relevant definitions/references/diagnostics, `debug` for an applicable live process, `eval` or shell for bounded structured operations, and `task` for independent isolated research. Browser is an `eval` capability: use it for UI that requires a browser, not backend-only checks. Computer use is disabled by default and should only be enabled for UI interaction that browser automation cannot safely perform. Prefer targeted reads/search and project commands over rereading whole files.

Use native compaction defaults for ordinary sessions. Compact only with concrete context pressure (such as imminent overflow or repeated loss of needed context), not at a universal percentage. Before an intentional route/session change, preserve decisions, scope, unresolved issues, relevant paths, evidence and next action in the kit's portable checkpoint/tracker when available. Use OMP `checkpoint` only if enabled and appropriate; use `rewind` only to undo an intentional checkpointed experiment after confirming the target. Neither is verification evidence. Do not stack router-side summarization/compression with OMP compaction without evidence context remains complete; keep artifact/spill references and retrieve exact failures when needed.

## Verification and recovery

For an explicit tracked implementation, use the installed kit's `.aiek/scripts/verify.py` and `.aiek/adapter.md` when they exist; otherwise use the adapter's documented checks. Select only checks relevant to the lane and task. A small change follows the kit's Small path rather than blindly running every verifier check. Report unavailable checks as unavailable. Never claim verification from a plan, stale evidence, or an unrun command. Reuse evidence only when its source/config fingerprint, scope, command and runtime identity (when relevant) still match; changed inputs require affected checks again.

Never automatically retry a mutating command or tool call with uncertain side effects. Diagnose a failure before choosing a repair. If blocked, cancelled, or out of time, report the unresolved state and evidence honestly; do not imply success. Do not launch work or consume a stop hook solely because a session is ending.

Do not log or transmit credentials, raw private source, full prompts, or customer data to telemetry or integrations. Normal provider use remains governed by the operator's approved data policy. Do not modify global configuration, auth, router settings, or provider routing under this policy.
