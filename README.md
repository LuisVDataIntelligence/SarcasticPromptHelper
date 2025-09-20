# TheRealPromptHelper

Central workspace for the refactored prompt & generation tooling.

## Key Directories
- `Restructure/` – Working notes and module breakdowns during refactor.
- `docs/` – Roadmap, rules, capability queries, advanced parameter list, assist vision, issue seeds.
- `refactor_prompthelper.md` – Original (now simplified) refactor guide.

## Quick Links
- [Roadmap](docs/ROADMAP.md)
- [Rules Quick Ref](docs/RULES_SHORT.md)
- [All Advanced Parameters](docs/ALL_BUTTONS_PARAMS.md)
- [ComfyUI Capabilities Queries](docs/COMFY_CAPABILITIES_QUERIES.md)
- [Layman Assist Vision](docs/LAYMAN_ASSIST_VISION.md)
- [Issue Seed List](docs/ISSUE_SEED_LIST.md)

## Milestone Flow (Summary)
M0 Skeleton → M1 Scene Core → M2 Gen Panel → M3 Output → M4 Modifiers → M5 Prompt Assist → M6 Profiles → M7 Advanced Params → M8 Polish → M9 Futures.

## Contribution Notes
Keep PRs small. Add tests before merging each milestone feature. Use the issue seed list to create structured issues (Who / What / Where / Why, leaving How to implementation phase).

## Design Checkpoints
- After Generation Panel (M2)
- After Prompt Assist (M5)
- Polish phase (M8)

## Advanced Params Deferral
Only introduce beyond basic model/sampler/scheduler at M7 to avoid churn.
