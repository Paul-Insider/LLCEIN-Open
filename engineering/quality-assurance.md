# Quality assurance

Our intended release process combines code review, automated checks and documented approval.

Validation should cover unit and integration behavior, database invariants, authorization failures, accessibility, responsive interfaces and recovery exercises. Security-sensitive changes require negative tests as well as successful-path tests.

Evidence should identify the tested revision, environment, scope and limitations. Failed or unexecuted checks must remain visible. A passing build alone is not evidence of production security.
