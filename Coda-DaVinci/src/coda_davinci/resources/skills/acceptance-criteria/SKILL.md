---
name: acceptance-criteria
description: Define observable criteria for the final video before construction. Select checks for appearance, environment, motion and physics based on the original task.
---

# Define acceptance criteria

Before construction, read the original task and inspect the supplied references. Define observable criteria for this round. For each criterion, state what the task requires, what the viewer should see, when to check it, and how much variation is acceptable.

Prioritize the subjects, relationships, event order, final state and visual goals that determine success. Scale the number of checks to the task and combine duplicates. Keep implementation choices such as coordinates, modeling techniques, bone counts and camera parameters out of the criteria unless the task requires them. Choose proxy complexity based on the visible result.

Use the relevant dimensions below.

## Character appearance

Identify each character by silhouette, hair, clothing and any distinctive features specified in the task. Check that the character remains recognizable across cuts, occlusions and revisits. Allow natural changes in perspective, expression, pose and lighting. For a requested change of appearance, specify when it begins and what should remain recognizable.

Check that faces in close-ups and limbs performing key actions are legible. Look for missing or extra limbs and identity swaps. Adjust expectations for distant figures according to their size on screen. Judge human placeholders by the identity, position and outcome of the action in the final video.

## Environment

Specify the main spaces, key object counts, relative positions, navigable paths and details that should persist on revisits. Track moving objects and changes such as doors opening at the relevant stages of the event. Completed changes should persist. Newly revealed areas should fit the established layout.

Derive visible quality requirements from the requested medium and style. Consider material differences, structural silhouettes, lighting depth and foreground and background detail. Examine important close-ups and large surfaces closely. Allow background variation to the extent that it preserves scene recognition and spatial coherence.

## Motion continuity and coordination

Describe each action through its initial state, key steps and outcome. Identify the participants and objects. Check grip, contact, support and release where relevant, along with coordination between body, hands, props and camera.

Inspect contact and separation, both sides of occlusions and cuts, and transitions between actions. Allow natural variations in timing and path while keeping the main events and their causal order clear. Use short consecutive clips for motion smoothness and individual frames for appearance and state.

## Physics

Check observable physical relationships that affect the outcome, such as gravity, inertia, collision propagation, support, containment and sustained motion. Use qualitative criteria unless the task or benchmark specifies quantitative relationships. Preserve any required precision.

Check for visible floating, penetration, unexplained disappearance and motion that violates the central physical requirement. Judge small errors in distant contacts by their visibility. Account for the requested animation style, fictional rules and intentional exaggeration.

## Register and maintain criteria

Call `set_acceptance_criteria(criteria=[...])`. Every criterion requires nonempty strings for `id`, `category`, `requirement`, `basis`, `check` and `tolerance`. Cite a task requirement or reference in `basis`, identify the event and time interval in `check`, and describe acceptable deviations in `tolerance`. Keep IDs stable. Criteria are frozen for this round, including repairs. Define new criteria for the next interaction and carry forward any state that must persist.

Gather evidence during construction and rendering. Once the final video is ready, call `request_video_acceptance(render_uuid=...)`. Allow up to three repairs per round. After the third rejection, make the last correction, inspect the result as the lead agent, submit the video directly and record outstanding issues in `remaining_issues`.
