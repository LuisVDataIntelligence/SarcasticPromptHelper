# Legacy Reference: Original PromptHelper README (Sanitized)

Source: `/Development/prompthelper/README.md`
Purpose: Historical reference for release & environment workflow.

## Quick Start (Legacy)
- Dev Port: 3005 (from `.env` in Development environment)
- Prod Port: 3000 (from `.env` in Prod environment)
- Uses dotenv at server start; environment overrides defaults.

## Release Flow (Legacy)
1. Stop dev server
2. Run unit tests
3. (Optional) regression script if present
4. Bump version (patch)
5. Update docs (CHANGELOG / ROADMAP)
6. Commit
7. Stop prod server
8. Copy dev build → prod (preserve prod `.env`)
9. Start prod server

## Scene Template Schema v2 Summary
- Stores full scene snapshot: tags (objects w/ weight, enabled, position), loras, controlnets, quickGroups, globalSettings, generationSettings.
- Highlights missing sampler / scheduler / model / vae values if not present in backend lists (advisory only).

See also: `scene_template_schema.md` (copied separately) for deeper structure.

No secrets were present in the original file; environment examples omitted deliberately.
