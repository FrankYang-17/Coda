---
name: subject-binding
description: Establish and reuse stable identities, outfit versions and single-view or character-sheet references across scenes and child agents. The harness resolves identity anchors and per-shot image bindings automatically.
---

# Bind subjects across shots

Before modeling a recurring person or animal, the lead agent registers the subject. Child agents use `get_subject` to reuse the same identity. Follow the character-appearance skill to prepare visual references.

## Registration and references

- Use `register_subject` to create a stable lowercase `subject_id`, specify `person` or `animal`, and supply `identity_caption`, `outfit_id` and `outfit_caption`.
- Separate identity from clothing. Record expression, action, wetness and held objects in the shot state.
- The first `bind_subject_reference` saves an identity anchor. It persists through outfit changes and replacement images. After inspecting a new reference, the lead agent can explicitly select it with `select_subject_identity_reference`. Earlier versions remain available.
- Specify the actual layout of an existing image as `single` or `character-sheet`. Every view on one sheet must show the same individual. Register different subjects separately.
- `get_subject` returns the current identity anchor, outfit references, layouts, file digests and versions. It copies the assets into the current agent's `inputs/subjects` directory.
- Use the latest revision for updates and image bindings to preserve changes made by other agents.

## Generate appearance references

`generate_subject_reference` uses `IMAGE_MODEL` with the standard `images.generate` and `images.edit` interfaces.

People default to character sheets and animals to single views. You can specify the layout explicitly. Without a `reference_path`, the tool edits the current outfit reference or stable identity anchor. Keep the identity across outfit changes.

Reuse cached images by default. Pass `regenerate=true` for intentional updates. A layout mismatch returns `layout_matches=false` and requires explicit regeneration. If the tool returns a background `job_id`, retrieve that job. Check uncertain submissions before requesting another generation.

## Scenes and shots

Add `subject_id` to the subject's Blender collection or root object. Use the same ID in the final manifest's `entity_id` and `visible_entity_ids`, including after a subject leaves and returns. Each `outfit_id` identifies a clothing or coat version. With multiple versions, specify the outfit in every shot where the subject appears.

```json
"subject_states": {"person_a": {"outfit_id": "formal", "state": "Wet jacket, carrying a case in the right hand"}}
```

With a single outfit version, `outfit_id` is optional. Omit `state` when unchanged.

The harness rebuilds registered subjects' `reference_bindings` from the current records. Image numbers are local to each request. The lead agent reads video-pe and writes the final prompt. Using the complete shot manifest, `video_model` supplies the stable identity image, current outfit image, layouts, file digests and shot states. Shared files are deduplicated across shots. One file can serve both identity and outfit.

Treat all views on a sheet as one subject. Keep panels, labels, neutral backgrounds and reference poses out of the finished video. Check identity consistency in the output. If a service rejects a required reference, report the failure and retain the binding requirement.

Once a new character sheet replaces a single-view identity anchor, the harness stops attaching the earlier image for identity. To retain it for framing or scene appearance, explicitly specify its role, such as `composition` or `environment`, in the manifest's `reference_bindings`.
