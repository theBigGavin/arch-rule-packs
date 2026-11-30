# 03-screaming-architecture

**Rule.** The structure must name the business, not the framework.

**Apply.** Top-level dirs are `billing/`, `appointments/` — not `controllers/`, `services/`, `models/`. A stranger should guess the product from `ls` alone.

**Violate when:** The team is one person shipping a throwaway internal tool — ceremony is debt you pay on loans you won't keep. Two layers: domain + adapters. Say so in the README.

**Agent protocol.** When you follow this rule, say so in the commit note. When you violate it, cite the exit clause verbatim — an unexplained violation is a violation of this pack.
