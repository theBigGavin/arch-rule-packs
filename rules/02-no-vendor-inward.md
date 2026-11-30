# 02-no-vendor-inward

**Rule.** Vendor names stay out of inner layers.

**Apply.** No `openai`, `gpt-4-turbo`, `postgres://` in use-case or domain files. The composition root is the single place that knows a vendor exists.

**Violate when:** The vendor's protocol *is* the domain contract — HTTP status codes in an API product, SQL in a query engine. Then naming it is honesty, not leakage.

**Agent protocol.** When you follow this rule, say so in the commit note. When you violate it, cite the exit clause verbatim — an unexplained violation is a violation of this pack.
