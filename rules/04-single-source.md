# 04-single-source

**Rule.** One fact, one owner. Everything else is derived.

**Apply.** Provider lists, feature flags, config values: exactly one file owns each; every other appearance is generated or computed from it.

**Violate when:** A replica with a *stated* invalidation rule and TTL is a cache-view, not a second owner — write the invalidation line next to it or the copy is a lie.

**Agent protocol.** When you follow this rule, say so in the commit note. When you violate it, cite the exit clause verbatim — an unexplained violation is a violation of this pack.
