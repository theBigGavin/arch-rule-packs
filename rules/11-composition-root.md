# 11-composition-root

**Rule.** One composition root per deployable.

**Apply.** The single file that wires vendors to ports. If three files `new` three adapters, the app has three architectures in hiding.

**Violate when:** Library code, not an app: the *consumer* owns the composition root. Expose constructors, never singletons.

**Agent protocol.** When you follow this rule, say so in the commit note. When you violate it, cite the exit clause verbatim — an unexplained violation is a violation of this pack.
