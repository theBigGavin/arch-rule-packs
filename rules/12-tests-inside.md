# 12-tests-inside

**Rule.** Tests speak to the inner circle.

**Apply.** Unit tests import use cases, not HTTP handlers or the DB. A framework upgrade must not break a unit test.

**Violate when:** The framework behavior under test *is* the risk (auth middleware semantics). Integration tests exist for that — mark them, keep them out of the unit tier.

**Agent protocol.** When you follow this rule, say so in the commit note. When you violate it, cite the exit clause verbatim — an unexplained violation is a violation of this pack.
