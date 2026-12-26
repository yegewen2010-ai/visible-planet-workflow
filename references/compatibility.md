# Capabilities and fallback behavior

The Skill consists of Markdown instructions and relative references. It requires no host SDK, network subscription, shell, package manager or particular model to read. A host must be able to load the instructions and obtain the required user answers. The capabilities below determine which parts of a requested viewer can actually be delivered.

## Agent environment

| Available capability | Preferred approach | When absent |
| --- | --- | --- |
| Skill discovery | Load the named folder through the host's documented mechanism | Supply SKILL.md and relevant references as context. Automatic activation is untested |
| Follow-up questions | Use the host's normal conversation mechanism | Return the intake in text and pause until answers arrive |
| Authorized project read | Inspect relevant files after intake | Ask for sanitized excerpts, event definitions and a topology description. Keep undocumented edges unknown |
| File writing | Create an isolated viewer and approved integration | Provide named file contents or a patch as text. Never claim changes were applied |
| Dependency installation | Reuse approved, versioned local dependencies | Use existing libraries or built-in browser APIs. Explain if the requested fidelity is blocked |
| Test runner or browser | Run scoped tests and inspect real frames | Perform available static checks and give a manual procedure. Record runtime and visual checks as unverified |
| Packaging | Preserve relative paths in a folder or archive | Return a file manifest and contents with assembly instructions |

## Viewer environment

Select on capability, not operating system name. Treat these as implementation options, not prerequisites for loading the Skill.

- **Web application.** A scoped same-origin channel can link open views when it is supported. Bind events to the current user and session. A channel name alone is not authentication. If cross-tab communication is unavailable, prefer an approved in-page panel or an existing authenticated event feed.
- **Server or worker.** Browser events cannot establish internal server traffic. Prefer existing authorized traces or a scoped read-only stream. Across isolated worker instances, local process memory may be incomplete. Identify gaps. Avoid new public diagnostics endpoints and unlimited polling.
- **Desktop, CLI or headless project.** Use an existing authorized event export, application hook or local viewer entry point. A saved trace requires separate replay consent. If no transport is available, preserve the topology and explain how to connect an approved source.
- **Offline or restricted network.** Bundle allowed assets locally, retain licenses and avoid remote fonts, CDNs and telemetry. File URLs may restrict modules, textures and live channels. Test direct opening separately. Document a permitted local serving option when necessary.
- **Graphics limitations.** Detect WebGL and resource failures. Provide a labeled 2D topology, accessible list or event table. Clearly state which 3D features are missing. Touch and keyboard alternatives should remain usable.

## Portability checks

Resolve references relative to the Skill directory, preserving filename case. Use UTF-8 and portable names. Do not embed machine paths, host command names or platform-specific tool identifiers in the core workflow. Keep any integration-specific code in the target project's adapter. Validate loading, asset paths, actual event access and rendering independently for each claimed environment. Reading the Skill on one host does not certify another.
