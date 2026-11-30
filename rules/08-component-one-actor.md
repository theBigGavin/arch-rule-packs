# 08-component-one-actor

**Rule.** A component answers to exactly one actor.

**Apply.** One module, one reason to change, one stakeholder whose request can rename it.

**Violate when:** Splitting one fact across two files makes two owners of it. If both halves change in the same commit every time, merge them back.

**Agent protocol.** When you follow this rule, say so in the commit note. When you violate it, cite the exit clause verbatim — an unexplained violation is a violation of this pack.
