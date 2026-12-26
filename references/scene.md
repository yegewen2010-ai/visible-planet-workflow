# Scene and interaction

## Composition

Use a genuine 3D camera, lit spheres and depth-aware labels. Use the project's existing renderer or a supported equivalent. Keep the central application in focus and group dependencies by role or distance. Use stable positions when nodes change. Scale by viewport and reserve room for the log. For a dense graph, group nodes and let users expand clusters.

Favor a restrained star field, atmospheric edges, slow rotation and distinctive textures. Keep visual effects secondary to the route and text. Use dashed paths for evidenced connections, with lower contrast for configured or inactive paths. A disconnected development tool may be shown as idle if requested. Do not imply an edge between unrelated nodes.

## Data and animation

| Signal | Suggested appearance | Additional cue |
| --- | --- | --- |
| Request dispatched | Violet beam | Arrow toward receiver |
| Response observed | Mint beam | Arrow toward caller |
| Observed failure | Coral beam or local alert | Error icon and text |
| Processing | Breathing halo | Pending count |
| Idle or unavailable | Steady halo or dim outline | Distinct text labels |

Anchor beams at sphere surfaces. Keep opposite directions distinguishable, queue rapid request and response pairs in causal order, and separate concurrent paths. Keep measured time independent of animation duration. For bursts, aggregate visually and show counts. Use a visible overflow indicator when events are dropped. Honor reduced motion with static directional highlights.

## Investigation

Place a collapsible scrollable log at lower left by default. Provide expand, filter, clear and pause-follow controls. Show event time, source, target, action, phase, result, measured duration and approved counts. Use details for correlation, redacted summaries and scoped error categories. Mark unavailable values explicitly. Selecting an event highlights its edge. Selecting a planet focuses it and offers matching events. Clearing the view must not delete application records.

## Navigation and accessibility

- Drag to look around, use W/S for forward and back, A/D for lateral movement and Q/E for elevation. Use the wheel for zoom, select a node to focus and press R to reset.
- Offer touch drag, pinch and visible reset. Support fullscreen when available. Keep shortcuts inactive while typing or interacting with dialogs. Clear movement on focus loss.
- Provide a keyboard-accessible node list and readable event text, visible focus, sufficient contrast and cues beyond color. Make the controls discoverable.
- Prevent labels and controls from obscuring each other in portrait, landscape, narrow and short windows. Recompute framing after resize. Avoid clipping the central node.

## Performance

Cap pixel density, share geometry, pool pulses and dispose of resources. Pause animation in hidden views and reconcile events on return. Avoid replaying an old burst as current traffic. Keep the text log usable even when graphics initialization fails.
