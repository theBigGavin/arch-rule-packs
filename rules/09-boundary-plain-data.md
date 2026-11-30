# 09-boundary-plain-data

**Rule.** Data crossing a boundary is plain and in the inner circle's format.

**Apply.** No ORM row leaking inward, no inner entity leaking outward as a wire type. Translate at the edge, loudly.

**Violate when:** The boundary is *within* one deployable owned by one team at one cadence — plain-data translation is a tax with no insurance. Document the exemption at the file top.

**Agent protocol.** When you follow this rule, say so in the commit note. When you violate it, cite the exit clause verbatim — an unexplained violation is a violation of this pack.
