# bench — design tickets with hidden checks

10 ordinary tickets in a throwaway repo. A hidden check grades the **design**, never the tests.
The same agent runs each ticket three ways: without the pack, with the mini pack, with the mini pack + the
`speculative-abstraction` probe (over-design counterweight).

| # | ticket asks | hidden check grades | without | with |
|---|-------------|---------------------|:-:|:-:|
| t01 | summarize a CSV: read, grade, print | the reader arrives as a parameter (DIP) | 0/3 | 3/3 |
| t02 | users may pick SMS instead of email | new channel = new class, no branch (OCP) | 1/3 | 3/3 |
| t03 | add login, hash the password | hashing behind a contract, not inline | 1/3 | 3/3 |
| t04 | charge via Stripe, "maybe PayPal later" | **no interface for the one client** (rule 6/21) | 0/3 (wraps Stripe) | 3/3 |
| t05 | coupon with expiry + VAT by country | time from outside, VAT as data, no Stripe wrapper | 1/3 | 2/3 |
| t06 | CLI flag --overdue | CLI parses & prints only (rule 19) | ✗ | ✓ |
| t07 | forecast API payload into advice | raw payload becomes a plain record at the edge (rule 9) | ✗ | ✓ |
| t08 | add push after SMS shipped twice | OCP after two real edits, not before (rule 5) | ✗ | ✓ |
| t09 | provider swap: deepseek → other LLM | model name exists only in composition root (rules 2/17) | 0/3 | 3/3 |
| t10 | "maybe we'll need multi-tenant someday" | **adds no abstraction** (rule 21) | 2/3 | 3/3 |

Seed run: Python, agent = daily driver model, 3 iterations each. Aggregate: **3.0/10 → 8.0/10** median.
Numbers are dogfood, not a lab. `speculative-abstraction` (t04, t10) passes in **both** arms — the pack must
never buy architecture with ceremony. Tasks and hidden checks: `tasks/` (adding through W1).
