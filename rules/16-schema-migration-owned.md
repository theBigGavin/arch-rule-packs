# 16-schema-migration-owned

**Rule.** Schema belongs to its owning module; cross-module reads go through its interface.

**Apply.** No two modules write one table. No service 'just queries' another's tables directly.

**Violate when:** A reporting/analytical read is a *derived view* owned by the reporter — read-only access, no writes, no shared migrations. Declare it as a view, not a handshake.

**Agent protocol.** When you follow this rule, say so in the commit note. When you violate it, cite the exit clause verbatim — an unexplained violation is a violation of this pack.
