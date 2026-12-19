---
name: scene-reference
description: Generate and inspect scene appearance references for text-to-video work before Blender construction, then bind them to the final video request.
---

# Scene appearance references

For text-to-video tasks without user-supplied images or video, identify the layout, main objects, counts, relative scale and areas the camera will reveal. Call `generate_scene_reference` to establish the finished appearance for Blender and the video model. The proxy conveys spatial relationships, counts, camera motion, contact and changes over time.

Specify the medium and visual style, architecture, silhouettes and proportions of key objects. Describe depth layers, the density of repeated features and traversable areas. Include materials, roughness, reflection, transparency, light sources, color temperature and contact shadows. Place the requested people or animals in the scene. Use character-appearance references for individual identities. Give concrete visual directions in place of generic quality adjectives.

Show the stable layout and finished look in the image. Express transfers, pickups, doors opening and changes in lighting through the proxy and shot descriptions. Generate one reference per distinct space and reuse its design on revisits. Edit the original image when the task calls for a change or inspection reveals a specific conflict.

For each submitted image, identify the space, its visual role and the shots or times when its movable objects and opening states apply. Check for restored objects, repeated actions or outdated states in later shots. If this occurs, edit the existing scene reference in the current session, preserve its stable design and specify the revised image's time range. Select compatible references and attribute bindings for each interval.

Design the finished scene from the task. If a proxy screenshot illustrates the layout, preserve that layout while recreating the intended structures, surfaces and lighting in the requested medium and style.

Wait for the tool and inspect the returned image. Check counts, spatial relationships, character placement, structure, materials and lighting. Correct conflicts with `regenerate=true` and inspect the revision. Consult the image during Blender construction to preserve silhouettes, openings, contact surfaces and the density of repeated elements during motion and occlusion.

Pass actual workspace paths in `reference_images` when calling `video_model`. In the prompt, assign appearance, materials and lighting to the scene reference. Assign layout, camera motion, actions, contact and event state to the Proxy Video. For image-to-video or video-to-video tasks, retain the user's original inputs. Reuse scene references across interaction rounds to maintain the same style.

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
