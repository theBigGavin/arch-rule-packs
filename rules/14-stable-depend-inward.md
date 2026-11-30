# 14-stable-depend-inward

**Rule.** Depend toward stability and abstraction.

**Apply.** A component many things depend on must be *abstract* (ports, protocols), so it can stay stable yet changeable. A leaf may be concrete.

**Violate when:** A stable leaf with zero variation (pure math, date formatting) gains nothing from abstraction. Abstract on demand, at the seam where variation was *observed*, not imagined.

**Agent protocol.** When you follow this rule, say so in the commit note. When you violate it, cite the exit clause verbatim — an unexplained violation is a violation of this pack.
