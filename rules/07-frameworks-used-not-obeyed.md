# 07-frameworks-used-not-obeyed

**Rule.** Frameworks are tools at the rim, not laws for the core.

**Apply.** You may swap the web framework in a week without touching use-case code. Framework types stop at the adapter edge.

**Violate when:** The framework's extension model *is* your architecture (middleware chains, Rails conventions for CRUD-only apps). Fighting it costs more than it saves — adopt, and isolate in one dir.

**Agent protocol.** When you follow this rule, say so in the commit note. When you violate it, cite the exit clause verbatim — an unexplained violation is a violation of this pack.
