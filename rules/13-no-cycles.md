# 13-no-cycles

**Rule.** No dependency cycles between components.

**Apply.** A cycle means one change ripples both ways; the cycle detector is the cheapest reviewer you will ever hire.

**Violate when:** Imports within one module that releases and changes as a unit are intra-component edges, not cycles. Draw the component boundary first, then run the detector.

**Agent protocol.** When you follow this rule, say so in the commit note. When you violate it, cite the exit clause verbatim — an unexplained violation is a violation of this pack.
