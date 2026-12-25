# Engineering standards

- Start by inspecting the existing repository, instructions and tests.
- Design by business capability. Keep module boundaries explicit and public contracts small.
- Prefer standard, maintained library features and simple, meaningful abstractions.
- Validate inputs and enforce authorization on the server; preserve business invariants with suitable transactional constraints.
- Use explicit, typed or validated contracts. Document errors, retries, timeout and version behavior.
- Keep secrets out of source and logs; use environment-specific configuration and synthetic local data.
- Write tests for the critical path, important failure states and regressions. Run the relevant checks and report limitations.
- Maintain reproducible setup, migrations, decision records, contracts and operations guidance.
- Avoid unrelated refactors and unapproved architecture or infrastructure changes.

See [the master manual](../../AI_SYSTEM_DESIGN_MASTER.md) for the full operating agreement.
