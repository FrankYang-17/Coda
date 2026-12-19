---
name: character-appearance
description: Design stable human appearance references for multi-shot video using cinematic character sheets, existing identity anchors and outfit-specific image edits. Use with subject-binding; this skill does not build proxy motion or replace the user's visual style.
---

# Character appearance and reference sheets

Use the same visual identity across scenes, viewpoints and clothing changes. Character sheets describe identity. The shot plan determines composition. The video service may still reject a reference.

## Identity and clothing

The lead agent registers each person and outfit through subject-binding. Appearance agents call `get_subject` first and reuse the existing ID, captions and references.

Use `identity_caption` for stable facial features, hair and body shape. Put clothing and accessories in `outfit_caption`. Record expressions, actions, wet clothing and held objects in the shot state.

The reference supplies the character's appearance to the video model. Follow character-animal-proxy for Blender geometry, accounting for framing, silhouette and action. The motion proxy conveys events in space. Preserve specific details from the request. For example, distinguish a button-up shirt from a crew-neck top and specify any requested collar, buttons or sleeve length. Keep unspecified design choices simple and consistent across shots.

## Choose reference assets

- Inspect a reliable existing portrait and bind it to the correct subject. Use it to make a sheet preserving the face, proportions and requested appearance.
- Bind an existing sheet with `bind_subject_reference(..., layout="character-sheet")` and reuse it.
- With no image, use `generate_subject_reference(..., layout="character-sheet")` to generate a sheet from the registered captions.
- Use `layout="single"` if the user requests a single view or direct use of the original image.
- If image generation is unavailable and the user did not request image creation, register the captions and state that no image is bound. If a sheet was requested, report the missing configuration and use only real asset paths.

The default layout is `character-sheet` for people and `single` for animals. Existing images remain available. If the tool returns `cached=true` and `layout_matches=false`, confirm that a new layout is required and set `regenerate=true`. With `reference_path=null`, the tool edits the existing image.

After inspecting and approving the sheet, the lead agent selects it with `select_subject_identity_reference(subject_id, outfit_id, expected_revision)`. The previous image remains in the version history and is retired from automatic identity submissions.

## Cinematic character sheets

Use one person and one outfit per sheet. Include:

- Front, three-quarter, side and rear full-body views with consistent proportions, hair and clothing.
- Clear facial views with expressions relevant to the role, such as neutral, smiling or focused.
- Necessary details of tailoring, material and footwear, with simple labels and background.

Keep faces visible and views proportional. Preserve accurate information about the source of the assets. In the final video, follow the action specified for each shot and use the sheet for appearance and expression.

## Respond to PrivacyInformation

`InputImageSensitiveContentDetected.PrivacyInformation` indicates that the service detected a possible real person in an input image. Inspect the submitted snapshots and identify the relevant character, identity or outfit reference.

For a character introduction sheet, show front, side and back views of one character with clothing construction, fabric details and a few expressions. Use a simple background, clear panels and view labels. For a generated fictional character, an illustration or 3D design sheet may also be appropriate. Preserve the identity, clothing and intended visual style.

Use `generate_subject_reference` with `layout="character-sheet"` and `regenerate=true`, describing the layout in the prompt. Inspect the new reference and bind it to the original subject and outfit IDs. The lead agent updates the selected identity and explicit reference paths before submitting a new video revision. Each retry must reflect an inspected revision of the reference.

## Outfit changes and revisions

The lead agent registers a new `outfit_id` for the existing `subject_id` before generating its reference. With `reference_path=null`, the image editing interface uses the initial identity anchor to change the outfit. To edit from another approved view, supply its workspace path.

Inspect each result for identity, clothing and consistency across panels. Evaluate the asset against the task independently of experimental scoring rules.

Retain earlier files and versions during revisions. The harness records history, source digests and layouts. If a submission times out with uncertain status, check the existing job before submitting again. Continue independent modeling work while waiting. If no other work remains, set `yield_time_ms` to 60000 in `wait_tool`.

## Delivery

Report the `subject_id`, `outfit_id`, current revision, sheet path and any remaining discrepancies. The lead and modeling agents retrieve the same asset with `get_subject`.

Leave fine facial and clothing details to the reference images and video model. The harness assigns image numbers and maps identity and clothing references for each request. Never reuse an image number from a previous request.

## Proxy representation

Represent the environment, props and animals with small assemblies of primitives
that preserve their coarse silhouette and orientation. Include the structures,
landmarks, supports and foreground/background layers needed by the scene. Preserve
requested counts, grouping, occupied space, trajectories, event order and endpoint
states. Use neutral illumination and contact shadows. Keep surface detail simple.

Represent each person with a cylinder torso and sphere head. Move this fixed whole
through the scene and change its facing direction. Invisible logical anchors track
holding, transfer and ownership. Maintain each person's identity, size and occupied
space across shots. Describe fine limb motion in the video prompt and review that
motion in the final video. Apply this representation consistently during repairs.

Record represented attributes, unrepresented requirements, functional exceptions
and entity parts in proxy_capabilities.json. Tag parts with c2v_entity_id and
c2v_part_role when useful. Describe visible geometry and logical state separately.
Inspect the proxy against what it represents and the final video against the
original task, including complete anatomy and natural movement.

## Identity and appearance

Before delegation, assign stable entity_id values, semantic descriptions grounded
in the request, and distinct identity colors (name and hex) to tracked subjects
and props. Share these definitions with children. After inspecting the proxy,
record the observed colors in shot_manifest.entity_map. In the generation prompt,
bind each observed color to the same entity ID and subject description. Bind
reference media using their actual labels. Identity colors serve as lookup markers;
the original request and appearance references determine the finished materials.

## Physics

Drive task-relevant physical processes with executed dynamics calculations or
appropriate simulation. Solve collision, support and nonpenetration for interacting
bodies. Use cloth simulation for required fabric deformation, fluid simulation for
pouring and splashing, particle systems for discrete grains, and gas/smoke simulation
for suspended clouds. Bake the required time interval and render the evaluated
states. Preserve consistent units and propagate physical state through events.

Material deformation may require additional geometry, particles or volumes. Keep
that detail tied to the requested process. Record initial conditions, parameters,
solver settings, cache paths and sampled outcomes in physics_evidence.json. Record
failed or unsupported simulations accurately. The helpers in
scene-assembly/resources/physics.py cover constant gravity and static support;
choose the appropriate solver for more complex interactions.

## Submission and continuation

Read video-pe and write the final generation prompt after inspecting the proxy.
Every Blender-route generation uses the current inspected proxy and its matching
manifest. For continued clips, reuse the saved scene and subject identities, update
the current state, and attach the controller-provided previous final frame.
