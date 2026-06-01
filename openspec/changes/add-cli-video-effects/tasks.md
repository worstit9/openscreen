## 1. CLI Foundation

- [ ] 1.1 Add a project-local `openscreen` CLI entrypoint and package bin/script wiring without requiring global installation
- [ ] 1.2 Implement command parsing for `help`, `inspect`, `snapshot`, `snapshots`, `audio`, `cursor`, `project`, `zoom`, `blur`, `text`, `edit`, and `export`
- [ ] 1.3 Implement shared parsing utilities for time values, paths, booleans, numbers, normalized coordinates, pixel coordinates, and JSON payloads
- [ ] 1.4 Implement `openscreen help`, `openscreen help <command>`, and `openscreen help json-schema`

## 2. Shared Project And Effect Core

- [ ] 2.1 Extract CLI-safe project creation/update helpers that reuse existing project persistence types and defaults
- [ ] 2.2 Add effect builder functions for zoom regions, blur annotation regions, and text annotation regions
- [ ] 2.3 Add coordinate normalization helpers that convert source-video pixels to normalized project coordinates
- [ ] 2.4 Add validation and error formatting for invalid timings, missing media, invalid coordinates, and unsupported options

## 3. Observation Commands

- [ ] 3.1 Implement `inspect --video` with duration, dimensions, cursor sidecar path, cursor sample count, and click count
- [ ] 3.2 Implement `inspect --project` with media paths and counts of timeline/effect regions
- [ ] 3.3 Implement `cursor list-clicks --video` using `<video>.cursor.json`
- [ ] 3.4 Implement `cursor at --video --time` with nearest or interpolated cursor position output
- [ ] 3.5 Implement `snapshot --video --at --out` with timestamp and dimension reporting
- [ ] 3.6 Implement `snapshots --video --every --out-dir` with a generated manifest
- [ ] 3.7 Implement `audio extract --video --out` with clear no-audio and unsupported-runtime errors

## 4. Mutation Commands

- [ ] 4.1 Implement `project create --video --out` with optional layout settings
- [ ] 4.2 Implement `zoom add` for project input and video-plus-output input
- [ ] 4.3 Implement `zoom add` support for pixel focus, normalized focus, custom scale, and `--focus auto`
- [ ] 4.4 Implement `blur add` for pixel and normalized bounds using existing blur annotation shape/data
- [ ] 4.5 Implement `text add` for explicit pixel position, normalized position, preset positions, text style, and timing
- [ ] 4.6 Implement `edit --json` and `edit --json-stdin` to apply batched zooms, blurs, and texts
- [ ] 4.7 Ensure all mutation commands preserve unrelated project fields and write valid `.openscreen` output

## 5. Export Command

- [ ] 5.1 Determine the safest supported export runtime for CLI invocation using existing renderer/exporter code
- [ ] 5.2 Implement `export --project --out --format` or return a clear unsupported-runtime error when unavailable
- [ ] 5.3 Implement `export --video --out --json` via a temporary or in-memory project when export runtime is available
- [ ] 5.4 Add progress and failure output suitable for scripts and MCP wrappers

## 6. Tests And Verification

- [ ] 6.1 Add unit tests for time parsing, coordinate normalization, JSON schema validation, and effect builders
- [ ] 6.2 Add project round-trip tests for project creation and effect mutation
- [ ] 6.3 Add cursor sidecar fixture tests for click listing and cursor lookup
- [ ] 6.4 Add CLI smoke tests for help, inspect, project create, zoom add, blur add, text add, and edit JSON
- [ ] 6.5 Run lint and relevant tests, then document any export-runtime limitations that remain
