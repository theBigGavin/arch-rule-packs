# 20-defect-is-ours

**Rule.** A boundary violation is a discipline failure, not a framework fault.

**Apply.** When rot appears, first ask who owns the fact and which arrow points the wrong way — before blaming the tool.

**Violate when:** The tool *is* the root cause when its defaults fight the Dependency Rule (ORMs leaking rows inward). Then fix the default (boundary layer), and say out loud which layer failed.

**Agent protocol.** When you follow this rule, say so in the commit note. When you violate it, cite the exit clause verbatim — an unexplained violation is a violation of this pack.
