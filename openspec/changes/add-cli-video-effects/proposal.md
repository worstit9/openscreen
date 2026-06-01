## Why

OpenScreen already has editor primitives for zoom, blur, text annotations, cursor telemetry, frame rendering, and project persistence, but these capabilities are only available through the UI. External multimodal agents need a deterministic way to inspect recordings and apply exact edit decisions without OpenScreen invoking an LLM itself.

## What Changes

- Add an `openscreen` CLI surface for inspecting recordings, extracting frame/audio evidence, reading cursor timing, creating projects, applying video effects, and exporting results.
- Add deterministic commands for zoom, blur, and text annotations that accept direct arguments and machine-readable JSON input.
- Add snapshot and cursor inspection commands so external LLMs can decide effect timing and position using video frames, extracted audio, and cursor events.
- Add help commands that document human-readable usage and machine-readable schemas for agent callers.
- Keep LLM invocation out of OpenScreen CLI; the CLI only observes media/project state and applies caller-provided parameters.

## Capabilities

### New Capabilities
- `cli-video-effects`: Deterministic command-line control for inspecting videos/projects, creating projects, applying zoom/blur/text effects, and exporting edited output.

### Modified Capabilities

## Impact

- Adds a Node/Electron-adjacent CLI entrypoint and package script/bin wiring.
- Reuses existing project persistence, cursor sidecar, annotation, zoom, blur, and export models where possible.
- May require extracting shared project/effect normalization logic from React components into CLI-safe modules.
- May require video metadata, frame snapshot, and audio extraction helpers callable outside the renderer UI.
- Introduces a stable command/schema contract for external tools and MCP wrappers.
