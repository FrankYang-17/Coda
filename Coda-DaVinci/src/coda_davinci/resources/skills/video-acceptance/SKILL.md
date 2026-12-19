---
name: video-acceptance
description: Independently inspect the final video against the acceptance criteria. Distinguish minor defects from required repairs and provide timestamped findings.
---

# Review the final video

Read the original task and this round's acceptance criteria. Inspect the candidate independently. Use the lead agent's notes to locate potential problems and base each judgment on visible evidence. Record a finding for every criterion. Inspect additional footage wherever the evidence for a core requirement is incomplete.

## Inspect the video

Review the entire timeline for subject identity, spatial layout, main events and final state. Check important close-ups, contact and release, both sides of occlusions and cuts, and revisits. Use `inspect_video` or another available inspection tool. Cite a timestamp or interval for each finding. Use dense consecutive frames to inspect fast motion, coordination and momentary intersections. Adjust sampling to the speed of the action.

Use reference images to check required attributes. The proxy helps locate problems in space and time. Judge delivery quality from the final video. For revisions, inspect the affected segments and their transitions, then verify that the subjects and scene remain consistent throughout.

## Required repairs

Request a repair when a visible issue affects the task:

- A required subject, object or event is missing, or a specified count, identity, relationship or sequence is wrong.
- A state change fails to occur, its result is unclear or the change is later undone without cause.
- A subject or object changes identity across a revisit or cut, key structures change or the spatial layout becomes incoherent.
- Teleportation, severe intersections, anatomical defects or broken contact obscure the action or disrupt coordination.
- A physical relationship contradicts the task and changes the course or outcome of an event.
- Persistent or prominent rough geometry, missing materials, poor lighting, severe blur or flicker undermines the requested visual quality or style.

For each repair, cite the criterion, time, visible defect and expected outcome. Suggest a specific change to the scene, action, camera, references or video prompt. Separate visible evidence from possible causes.

## Minor issues

Consider screen area, duration, recurrence and effect on the main event. Minor issues may include small differences in distant details, brief contact errors, plausible lighting or perspective changes and permitted variations in timing.

A single error in identity, a specified attribute or a causal outcome can warrant repair. Reassess minor defects that persist or cover a major subject. Check both visual quality and the correctness of the scene and events. Retain findings for satisfied criteria and focus repairs on observed issues.

## Submit the review

Read `inputs/criteria.json` and inspect `inputs/candidate.mp4`. Select timestamps with `inspect_video` and retrieve the frames through `wait_tool`. Consult `inputs/references.json` when available. Inspect consecutive frames for movement, contact and transition continuity.

Call `submit_video_acceptance(checks=[...], summary=...)`. Supply `id`, `status`, `evidence` and `repair` for every check. Use `pass`, `minor`, `rework` or `unverified`. In `evidence`, record the actual time and what is visible. For `rework` or `unverified`, specify a repair or the additional inspection needed. Cover every frozen criterion and add separate checks for any omitted core requirements. The tool returns `accepted=true` only when all checks are `pass` or `minor`.

Each round allows up to three repairs. Review again after each of the first two repairs. After the third rejection, the lead agent makes the final repair, inspects the result and calls `finish` directly. Further independent reviews are skipped. If the repair fails, deliver the best available video. Record outstanding issues in `remaining_issues` and indicate in the delivery record that the repair limit was reached.
