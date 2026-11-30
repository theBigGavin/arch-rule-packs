# 18-names-are-documentation

**Rule.** Names cite the problem domain, not the solution.

**Apply.** `apply_refund()`, not `post_to_stripe()`; `SubscriptionPolicy`, not `SubscriptionHelper`.

**Violate when:** Speed-of-light internal names in a prototype you will delete in a week. Names are debt only in code that outlives the prototype.

**Agent protocol.** When you follow this rule, say so in the commit note. When you violate it, cite the exit clause verbatim — an unexplained violation is a violation of this pack.
