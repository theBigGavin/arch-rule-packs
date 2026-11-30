# 15-fail-loud-at-edges

**Rule.** Errors cross boundaries as the inner circle's error types.

**Apply.** Adapter catches vendor exception, raises domain exception. The core never imports a vendor's error class.

**Violate when:** Logging/retry layers need the raw exception — attach it (`cause`), but the raised *type* stays domain-side. Swallowing counts as violating this rule.

**Agent protocol.** When you follow this rule, say so in the commit note. When you violate it, cite the exit clause verbatim — an unexplained violation is a violation of this pack.
