# AGENTS.md — statement-camt

<!-- gen-agents-md v1 managed: begin (regenerate with scripts/gen-agents-md.py) -->
Generated 2026-12-09 from engineering-standards/estate.yml.

**What this is**: ISO 20022 CAMT.053 bank statement adapter producing recon-kit Statements: both balances (opening/closing) verified against the entries, booked-only entries, sign-normalised at the boundary. The first of recon-kit's declared external-format adapters (its notes reserved OFX/CAMT to separate crates). Depends on recon-kit =0.1.0. Registered 2026-10-24, round 27.

| Registry | |
|---|---|
| area | money |
| status | core |
| crates.io | `statement-camt` |
| site | https://statement-camt.wyattau.com/ |
| docs tier | k |

**Canon**: validation ladder and invariants live in engineering-standards/
AGENTS.md; fleet rules in ~/.config/opencode/instructions/; key pattern
in the estate-keys skill. Dogfood before writing: `gh search code --owner WyattAu`.
<!-- gen-agents-md v1 managed: end -->

<!-- hand-authored: preserved on regeneration -->
## Hard rules

- (repo-specific rules; what would break if an agent ignored them?)

## Known traps

- (lessons that cost real debugging time)
<!-- end hand-authored -->

## Where the truth lives

| Concern | File |
|---|---|
| Hard rules and known traps | `AGENTS.md` |
| Crate manifest | `Cargo.toml` |
| Implementation | `src/` |
| Test coverage | `tests/` |
| Supply chain evidence | `supply-chain/` |
| Release history | `CHANGELOG.md` |
