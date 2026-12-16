# Skill application protocol v0.2.0
Canonical source: minhvd-WD/chatgpt-devops-skills, REGISTRY.md. Never guess a repository alias or search for a different repository when this source is known.
1. Discover: use the registry for operational workflows, not simple conceptual questions. Choose the smallest applicable set.
2. Load: resolve the current main commit and read selected SKILL.md files and dependencies at that revision. Reuse the loaded version within the same operation unless it changes or a new task begins. Report unavailable sources and status; do not claim loading from memory.
3. Bind: verify host, shell, target, tool availability, authorization, existing run context and credential lifecycle. Do not recreate valid state.
4. Apply: propose the next evidence-dependent step, separate reads from changes, preserve rollback and secret handling. Drafts require explicit user opt-in; repository maintenance approval is not production execution approval.
5. Validate: assert exact positive/negative outcomes, distinguish command success, reconciliation and functional behavior; mark untested results UNKNOWN. Record deviations rather than inventing PASS.
6. Learn: at handoff include concise skill/version/commit and feedback only if useful. Never publish private evidence; propose sanitized backlog changes for approval.
The registry is the compatibility entrypoint and contains these essential rules directly. No additional Project Instruction is required IF the existing instruction already retrieves the correct registry and permits the skill status. This protocol cannot change or override project instructions, connector access, or guarantee automatic invocation.
