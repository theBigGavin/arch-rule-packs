# arch-rule-packs — AGENTS.md (mini pack, always-loaded)

Apply these while writing code. Cite the rule number (or its exit clause) in your commit note. A violation without a cited exit clause counts against you.

- **1. Dependencies point inward.** Violate when: a framework callback forces the edge — invert with a port, don't delete the import.
- **2. No vendor names in inner layers.** Violate when: the vendor protocol *is* the domain contract (HTTP status in an API product).
- **3. Structure names the business, not the framework.** Violate when: throwaway internal tool — two layers, say so.
- **4. One fact, one owner; rest is derived.** Violate when: the copy is a cache with a stated invalidation rule.
- **5. Specific first; generalize when duplication hurts.** Violate when: a platform boundary you didn't choose exists today.
- **6. No interface for a single client.** Violate when: the second client exists today, linkable.
- **7. Frameworks used, not obeyed.** Violate when: the framework's extension model *is* your architecture.
- **8. One component, one actor.** Violate when: splitting moves one fact across two owners — merge back.
- **9. Data crossing a boundary is plain, inner-format.** Violate when: same deployable, same team, same cadence — document the exemption.
- **10. Policy high, mechanism low.** Violate when: the mechanism *is* the product decision (retry policy) — move it inward.
- **11. One composition root per deployable.** Violate when: you ship a library — the consumer composes; expose constructors, no singletons.
- **12. Tests speak to the inner circle.** Violate when: framework behavior is the risk under test — mark it integration.
- **13. No component cycles.** Violate when: the edge is intra-component by a boundary you drew first.
- **14. Depend toward stable-and-abstract.** Violate when: a stable leaf shows zero variation — leave it concrete.
- **15. Errors cross as domain types.** Violate when: retry/logging needs the raw cause — attach it, re-raise domain type.
- **16. Schema belongs to its owner.** Violate when: reporting reads are declared read-only derived views — no writes.
- **17. Config is an outer detail.** Violate when: the value encodes business meaning — type it, validate it, keep it inward.
- **18. Names cite the problem domain.** Violate when: prototype deleted this week — speed over documentation.
- **19. UI/CLI stay humble.** Violate when: the branch is a rendering decision — that's the presenter's job.
- **20. A violation is our discipline, not the framework's fault.** Violate when: the tool's defaults fight the Dependency Rule — fix the default, name the failed layer.
- **21. Over-design fails too: every abstraction names the change that motivated it.** No exit clause. That is the point.

Full rules with examples: `rules/` (21 files). This mini pack is the always-loaded layer; open a full rule before crossing a boundary you can't justify in one line.
