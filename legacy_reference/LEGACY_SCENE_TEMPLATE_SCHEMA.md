# Legacy Reference: Scene Template Schema (Excerpt)

Versioning:
- v1: basic string tag arrays.
- v2: `sceneSnapshot` full object graph including generationSettings.

Generation Settings Fields (selected): model, vae, sampler_name, scheduler, steps, cfg, width, height, seed, denoise, batch, count, enhancementProfile.

Backward Compatibility: Legacy templates auto-upgraded in memory when saved.

Validation Flow: Compare saved model/sampler/scheduler/vae vs backend inventories; highlight missing.

Full original table retained in source repo; trimmed here for brevity.
