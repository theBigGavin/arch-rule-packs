# 06-no-interface-for-one-client

**Rule.** No abstraction for a single client (YAGNI with a trigger).

**Apply.** One implementation, one caller → concrete class. The interface arrives with the second implementation, not before it.

**Violate when:** The second client exists *today* in another repo you can paste a link to. Otherwise 'we might need it' is fortune-telling.

**Agent protocol.** When you follow this rule, say so in the commit note. When you violate it, cite the exit clause verbatim — an unexplained violation is a violation of this pack.
