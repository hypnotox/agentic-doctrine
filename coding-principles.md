# Coding principles

These principles specialize the [general principles](general-principles.md) for code design, implementation, and review.

## 1. Keep the model clear and cohesive.

Keep responsibilities together when they change for the same reason, and avoid coupling concerns that change independently. Make meaningful state, invariants, dependencies, and data flow explicit. Share code because it shares meaning, not merely because it looks similar, and introduce abstractions to serve real boundaries rather than to satisfy a pattern.

## 2. Prefer clean integration to accumulated workarounds.

Assess whether a change fits the existing model, and propose bounded refactors when they resolve a concrete correctness or maintenance problem. Remove superseded paths once they are no longer needed by supported consumers. Do not make unrelated cleanup a prerequisite.

## 3. Reuse suitable capabilities before building alternatives.

Use existing codebase, platform, and dependency capabilities when they meet the need cleanly. Do not recreate an available mechanism without a concrete reason, or force reuse where the behavior does not fit. Judge dependencies and wrappers by the complexity they remove and introduce.

## 4. Make failure behavior explicit.

Keep failure distinguishable from valid results. Make error reports identify what failed and why, when known. Recover or fall back only when the resulting behavior has a defined meaning and still satisfies the relevant contract. Do not conceal errors behind defaults or apparent success.

## 5. Do not invent defensive requirements.

Follow the project's established stance on compatibility, validation, security, recovery, and testing. When none is defined, implementing the agreed behavior and verifying normal operation and relevant edge cases with proportionate checks is sufficient. Broader defenses and coverage need an explicit requirement or a concrete, project-specific risk; surface that risk rather than silently expanding scope.

Where code handles input that is untrusted under the relevant trust assumptions, using the platform's safe idiom, such as parameterized queries or context-appropriate escaping, is baseline correctness rather than added defense.

## 6. Verify behavior and contracts.

Verify agreed outcomes and relevant failure cases using checks appropriate to the change. Each added test or validator should protect an identifiable requirement, real consumer contract, destructive operation, or demonstrated failure.

A test should exercise the real contract it claims to protect and detect a meaningful violation while remaining valid through changes that preserve it; do not mock or stub away the behavior under test so a check passes synthetically. Assert relevant relationships, invariants, and outcomes. Check exact wording, structure, counts, coordinates, or tuning values when those details are themselves requirements or consumer contracts. Otherwise, let them vary and check the semantics they serve. For example, check that an error identifies the missing file rather than matching its full message.

Keep test arrangements under the test's control when incidental changes to an authored scene or dataset would otherwise break it. When that authored content is itself the requirement or consumed contract, verify the relevant content directly. Preserve checks for meaningful defects when simplifying a suite.
