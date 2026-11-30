# 17-config-is-detail

**Rule.** Configuration values are outer-circle data.

**Apply.** Model names, endpoints, limits arrive from the environment/composition root; the core receives plain values, never a config SDK.

**Violate when:** A value that encodes business meaning (price, tier name) is domain data — keep it typed and inward-validated. Config *delivery* stays outward.

**Agent protocol.** When you follow this rule, say so in the commit note. When you violate it, cite the exit clause verbatim — an unexplained violation is a violation of this pack.
