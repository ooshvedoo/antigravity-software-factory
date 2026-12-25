# Adversarial PR & Code Review Checklist

1. **Spec Compliance**: Does the raw diff satisfy every requirement in `docs/specs/<slug>-discovery.md` without violating Non-Goals?
2. **Test Rigor (Anti-Weak-Test Audit)**:
   - Do tests fail when the fix is reverted?
   - Do tests cover *all* affected files, patterns, and edge cases rather than a single sample?
   - Are cross-file invariants (registries, configs, schemas, UI views) programmatically enforced?
3. **Scope Discipline**: Are changes minimal and free of unrequested rewrites?
4. **Correctness & Security**: No unhandled errors, race conditions, secret leaks, injection risks, or broken migrations.
5. **Verdict**: Output `APPROVED` or `CHANGES_REQUESTED` with exact `file:line` citations.
