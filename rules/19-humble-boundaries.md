# 19-humble-boundaries

**Rule.** UI, CLI, and handlers stay humble.

**Apply.** They parse input, call a use case, render output. Zero business branches in a view.

**Violate when:** Rendering decisions (empty-state logic, formatting rules) legitimately live in the presenter. A branch there is honest; a pricing rule there is not.

**Agent protocol.** When you follow this rule, say so in the commit note. When you violate it, cite the exit clause verbatim — an unexplained violation is a violation of this pack.
