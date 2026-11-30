# 01-dependency-rule

**Rule.** Source dependencies point inward.

**Apply.** Toward higher-level policy. An inner layer never names an outer-layer entity, table, or vendor type.

**Violate when:** A framework's own callback forces an outward edge (event handler registered at boot). Invert with a port defined inside; do not silence the import.

**Agent protocol.** When you follow this rule, say so in the commit note. When you violate it, cite the exit clause verbatim — an unexplained violation is a violation of this pack.
