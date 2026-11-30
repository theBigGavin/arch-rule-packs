# 05-specific-before-general

**Rule.** Write the specific version first; generalize when duplication hurts.

**Apply.** A second and third call site that actually differ reveal the real seam. Abstractions invented before pain are guesses with maintenance budgets.

**Violate when:** A platform boundary you did not choose — SDK contract, DB wire format — exists today. Generalize at the boundary, keep the inside specific.

**Agent protocol.** When you follow this rule, say so in the commit note. When you violate it, cite the exit clause verbatim — an unexplained violation is a violation of this pack.
