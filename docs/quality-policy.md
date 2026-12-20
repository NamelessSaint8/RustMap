# Engineering quality policy

Functionality, correctness, security, accessibility, and product goals come first. The same policy applies to every human and coding agent.

- Target Code Health average at least 9.75/10, minimum 9.50 per scored source, test and fixture file. CodeScene alerts and its new-code quality gate use 10/10.
- Target mean cyclomatic complexity below 2 per production language and maximum function complexity at most 15. Measure absolute decision counts to validate consolidation.
- Target normalized mean maintainability index above 30, progressing through 20 and 25 where comparable measurements exist.
- Target production line coverage at least 80% overall, 90% for critical modules and 95% for new and changed lines.
- Target zero measured duplication, full architecture-rule compliance and controlled coupling and source LOC. Preserve stronger established floors.

Search for equivalent domain logic before adding it. Reuse maintained validators, policy, transformations, state transitions and error handling where semantics match. Consolidate repeated behavior, simplify decision paths and preserve distinct platform or protocol requirements. Use focused behavior, failure and regression tests. Do not change scope or weights to improve a metric artificially. Treat existing below-target measurements as remediation debt. Any relaxation of an established gate requires owner review.

CodeScene uses the Pay Down Tech Debt profile with all standard health rules and goals. The versioned profile can be activated as Configuration as code once it reaches the default branch. Keep PR health reviews and native coverage evaluations enabled. The coverage submission job delivers the real test reports; CodeScene publishes its independent evaluation. Maintain the existing regression gates and require verified check contexts through GitHub branch rules. Record comparable independent metric baselines before imposing numeric static limits.

## Coverage measurement

The coverage lane uses the existing Linux workspace scope, excluding the Tauri GUI and Python extension from that instrumented run, and the existing OS/GUI test matrix continues to verify those builds. The native project evaluation includes uninstrumented sources. The measured headless LCOV reference is 19,958/29,821 lines (66.93%, including the tool-reported inline tests). A second run on identical production source reported 19,957/29,821, so CI keeps the original reference ratio with a one-covered-line tolerance for observed instrumentation variance. The 80% overall goal remains active. The local matching command is `cargo llvm-cov --locked --workspace --exclude rustmap-gui --exclude rustmap-python --lcov --output-path coverage/lcov.info` on Linux with libpcap and the pinned toolchain. Preserve packet parsing, bounded scanning, protocol behavior, cancellation and error handling.
