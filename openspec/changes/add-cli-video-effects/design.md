## Context

OpenScreen stores recordings under the app user-data recordings directory and represents editable work as project data containing media paths plus editor state. The editor state already includes zoom regions, annotation regions, blur data, layout settings, cursor settings, and export settings. Cursor telemetry is stored beside recordings as `<videoPath>.cursor.json` and is already consumed by preview/export code for cursor rendering and auto-focus zoom.

External multimodal agents can reason over screenshots, audio transcripts, cursor clicks, and video metadata, but they need a stable deterministic interface for gathering evidence and applying exact effect parameters. The CLI must therefore act as a media/project manipulation layer, not as an LLM client.

## Goals / Non-Goals

**Goals:**

- Provide an `openscreen` CLI with discoverable help and machine-readable schemas.
- Let callers inspect video/project metadata, generate snapshots, extract audio, and read cursor telemetry/clicks.
- Let callers create `.openscreen` projects from videos.
- Let callers apply zoom, blur, and text effects using direct command arguments or a JSON payload.
- Let callers export projects or direct video-plus-effect inputs through existing export behavior where practical.
- Keep commands deterministic and suitable for MCP wrappers or agent tool calls.

**Non-Goals:**

- The CLI will not call LLM providers, run prompts, choose models, or make creative decisions.
- The CLI will not replace the interactive editor UI.
- The first implementation will not require cloud services or global package installation.
- The first implementation will not invent a new project format when existing `.openscreen` project data can represent the edit.

## Decisions

### Decision: Use Existing Project Data As The Write Target

The CLI will create or update `.openscreen` project files rather than writing effects into the video container. Export can later render those effects to MP4/GIF.

Rationale: current app architecture already persists edit state separately from media and uses that state for preview/export. This keeps CLI edits reversible and visible in the UI.

Alternative considered: embed effect metadata into the video file. Rejected because existing playback/export paths do not consume embedded metadata and it would make edits harder to inspect or undo.

### Decision: Split Observation Commands From Mutation Commands

Observation commands include `inspect`, `snapshot`, `snapshots`, `audio extract`, and `cursor` subcommands. Mutation commands include `project create`, `zoom add`, `blur add`, `text add`, `edit`, and `export`.

Rationale: external LLMs need to gather evidence separately from applying edits. Keeping this boundary makes behavior testable and prevents hidden inference in mutation commands.

Alternative considered: a single `smart-zoom` or `suggest` command. Rejected because it implies OpenScreen makes semantic decisions or invokes an LLM.

### Decision: Accept Both Direct Arguments And JSON Batch Input

Single-effect commands will support direct arguments like `--start`, `--end`, `--x`, `--y`, `--cx`, `--cy`, and `--scale`. The `edit --json` command will support batch application of zooms, blurs, and texts in one invocation.

Rationale: direct flags are easy for humans and simple agents; JSON is safer for multi-effect plans and MCP wrappers.

Alternative considered: only file-based plans. Rejected because the desired interface should support direct argument passing without requiring temporary files.

### Decision: Normalize Coordinates At CLI Boundary

The CLI will accept either pixel coordinates (`--x`, `--y`, `--width`, `--height`) or normalized coordinates (`--cx`, `--cy`, `--w`, `--h`). Pixel values will be converted to normalized project coordinates using source video dimensions.

Rationale: multimodal models often identify pixel positions from snapshots, while OpenScreen effect state uses normalized coordinates in several places.

Alternative considered: require normalized coordinates only. Rejected because it makes frame-based reasoning harder for callers.

### Decision: Keep Shared Effect Builders CLI-Safe

Implementation should extract pure builders/normalizers for project creation and effect insertion from UI components where needed. CLI code should avoid importing React components or renderer-only modules.

Rationale: the CLI needs deterministic Node execution and unit-testable behavior.

Alternative considered: drive the existing UI through automation. Rejected because it is brittle and not appropriate for agent tool use.

### Decision: Help Includes Human Usage And Machine Schemas

`openscreen help` and subcommand help will describe commands, while `openscreen help json-schema` will print accepted JSON shape for batch effects.

Rationale: agents need a compact contract for valid parameters; humans need examples.

Alternative considered: README-only documentation. Rejected because CLI users and MCP wrappers need discoverability at runtime.

## Risks / Trade-offs

- Headless export may require browser/Electron APIs not available in a plain Node process → Start by making project mutation reliable, then wire export through the safest existing export runtime.
- Frame snapshot/audio extraction may need platform codecs or Electron/Chromium media behavior → Keep output errors explicit and add fixture tests for supported media.
- Project schema drift between UI and CLI could corrupt projects → Reuse shared project persistence normalizers and round-trip tests.
- Direct shell JSON can be quoting-sensitive → Support both `--json` inline payloads and `--json-stdin` for robust agent calls.
- Pixel coordinate conversion can be wrong when snapshots are scaled/cropped → Include source dimensions in `inspect` and snapshot metadata; document that pixel args refer to source video pixels unless `--snapshot-width/--snapshot-height` mapping is provided.
