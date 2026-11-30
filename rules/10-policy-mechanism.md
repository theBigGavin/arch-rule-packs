# 10-policy-mechanism

**Rule.** Policy high, mechanism low.

**Apply.** The use case decides *what*; adapters decide *how*. A business rule never contains a connection string, a CSS class, or a cron expression.

**Violate when:** The business rule genuinely *is* a mechanism ('retry exactly 3 times with 2s jitter' is a product decision). Then it is policy — move the number inward, keep the tuning outward.

**Agent protocol.** When you follow this rule, say so in the commit note. When you violate it, cite the exit clause verbatim — an unexplained violation is a violation of this pack.
