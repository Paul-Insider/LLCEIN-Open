# Architecture principles

Our engineering direction favors Rust for service logic and PostgreSQL for transactional data. The objective is predictable behavior, explicit interfaces and clear authorization boundaries.

Business invariants should be enforced in trusted services and transactional storage. External integrations should use validated contracts, bounded retries and idempotency where appropriate. Public interfaces should remain independent of internal implementation details.

Architecture reviews should consider failure modes, data isolation, maintainability and recovery. This document describes principles, not a production topology or a verified deployment.
