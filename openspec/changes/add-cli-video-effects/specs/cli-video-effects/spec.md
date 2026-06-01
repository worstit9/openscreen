## ADDED Requirements

### Requirement: CLI Help And Schemas
The system SHALL provide an `openscreen help` command that documents available CLI commands, subcommands, required arguments, examples, and a machine-readable JSON schema for batch edit input.

#### Scenario: Show top-level help
- **WHEN** the caller runs `openscreen help`
- **THEN** the CLI prints available commands including inspect, snapshot, snapshots, audio, cursor, project, zoom, blur, text, edit, export, and help

#### Scenario: Show command-specific help
- **WHEN** the caller runs `openscreen help zoom`
- **THEN** the CLI prints accepted zoom arguments, coordinate formats, timing formats, and examples

#### Scenario: Show batch JSON schema
- **WHEN** the caller runs `openscreen help json-schema`
- **THEN** the CLI prints a machine-readable schema for supported batch edit payloads

### Requirement: Deterministic CLI Boundary
The CLI SHALL NOT invoke LLM providers, choose language models, execute prompts, or infer semantic edit decisions from media content.

#### Scenario: Apply caller-provided decisions
- **WHEN** the caller provides exact zoom, blur, or text parameters
- **THEN** the CLI applies those parameters without calling an external LLM service

#### Scenario: Gather evidence only
- **WHEN** the caller runs observation commands such as `inspect`, `snapshot`, `audio extract`, or `cursor list-clicks`
- **THEN** the CLI returns media evidence or metadata without generating semantic edit suggestions

### Requirement: Video And Project Inspection
The system SHALL provide CLI commands to inspect video and project metadata needed by external tools to make edit decisions.

#### Scenario: Inspect a video
- **WHEN** the caller runs `openscreen inspect --video <path>`
- **THEN** the CLI reports video path, duration, dimensions when available, cursor sidecar path, cursor sample count when available, and click count when available

#### Scenario: Inspect a project
- **WHEN** the caller runs `openscreen inspect --project <path>`
- **THEN** the CLI reports project media paths and counts of existing zoom, blur, text, trim, speed, and annotation regions

### Requirement: Frame Snapshot Extraction
The system SHALL provide commands to extract one or more video frame snapshots at caller-selected timestamps.

#### Scenario: Extract one snapshot
- **WHEN** the caller runs `openscreen snapshot --video <path> --at 8.2s --out <image>`
- **THEN** the CLI writes an image for the requested timestamp and reports the timestamp and source video dimensions

#### Scenario: Extract repeated snapshots
- **WHEN** the caller runs `openscreen snapshots --video <path> --every 1s --out-dir <directory>`
- **THEN** the CLI writes timestamped frame images into the output directory and reports a manifest of generated frames

### Requirement: Audio Extraction
The system SHALL provide a command to extract audio from a video file for external transcription tools.

#### Scenario: Extract audio track
- **WHEN** the caller runs `openscreen audio extract --video <path> --out <audio>`
- **THEN** the CLI writes an audio file when the source has audio and reports a clear error when no audio track is available

### Requirement: Cursor Data Access
The system SHALL provide commands to read cursor telemetry and click events from the recording sidecar file.

#### Scenario: List cursor clicks
- **WHEN** the caller runs `openscreen cursor list-clicks --video <path>`
- **THEN** the CLI returns click events with timestamp, normalized coordinates, and cursor metadata when available

#### Scenario: Read cursor at time
- **WHEN** the caller runs `openscreen cursor at --video <path> --time 8.2s`
- **THEN** the CLI returns the interpolated or nearest cursor position for that timestamp

### Requirement: Project Creation
The system SHALL provide a command to create an `.openscreen` project from a video path and optional initial editor settings.

#### Scenario: Create project from video
- **WHEN** the caller runs `openscreen project create --video <video> --out <project>`
- **THEN** the CLI writes a valid `.openscreen` project referencing the video and default editor state

#### Scenario: Create project with layout options
- **WHEN** the caller includes options such as `--aspect`, `--padding`, `--wallpaper`, or `--shadow`
- **THEN** the CLI stores those settings in the created project using the existing project format

### Requirement: Zoom Effect Application
The system SHALL provide commands to add zoom effects to a project or to a new project created from a video.

#### Scenario: Add zoom with pixel focus
- **WHEN** the caller runs `openscreen zoom add --project <project> --start 8.2s --end 10.8s --x 1430 --y 690 --scale 2.3`
- **THEN** the CLI adds a zoom region whose focus matches the normalized source-video position of the provided pixels

#### Scenario: Add zoom with normalized focus
- **WHEN** the caller runs `openscreen zoom add --project <project> --start 8200ms --end 10800ms --cx 0.745 --cy 0.639 --scale 2.3`
- **THEN** the CLI adds a zoom region with the provided normalized focus and scale

#### Scenario: Add cursor-following zoom
- **WHEN** the caller runs `openscreen zoom add --project <project> --start 12s --end 18s --focus auto --scale 2.0`
- **THEN** the CLI adds a zoom region using auto focus mode so existing playback/export follows cursor telemetry during the region

### Requirement: Blur Effect Application
The system SHALL provide commands to add blur effects to a project or to a new project created from a video.

#### Scenario: Add rectangular blur with pixel bounds
- **WHEN** the caller runs `openscreen blur add --project <project> --start 15s --end 22s --x 1200 --y 300 --width 420 --height 160 --intensity 18`
- **THEN** the CLI adds a blur annotation region covering the normalized source-video bounds represented by the provided pixels

#### Scenario: Add blur with normalized bounds
- **WHEN** the caller runs `openscreen blur add --project <project> --start 15000ms --end 22000ms --cx 0.68 --cy 0.28 --w 0.22 --h 0.15 --intensity 18`
- **THEN** the CLI adds a blur annotation region using the provided normalized bounds and blur intensity

### Requirement: Text Annotation Application
The system SHALL provide commands to add text annotations to a project or to a new project created from a video.

#### Scenario: Add text at explicit position
- **WHEN** the caller runs `openscreen text add --project <project> --start 4s --end 7s --text "One-click setup" --x 960 --y 840 --font-size 42`
- **THEN** the CLI adds a text annotation at the normalized source-video position represented by the provided pixels

#### Scenario: Add text at preset position
- **WHEN** the caller runs `openscreen text add --project <project> --start 4s --end 7s --text "One-click setup" --position bottom-center`
- **THEN** the CLI adds a text annotation using the requested preset position

### Requirement: Batch Edit Input
The system SHALL provide an `edit` command that accepts a batch JSON payload directly as an argument or through standard input.

#### Scenario: Apply inline JSON payload
- **WHEN** the caller runs `openscreen edit --video <video> --out <project> --json '<payload>'`
- **THEN** the CLI creates or updates the project and applies all valid zoom, blur, and text entries from the payload

#### Scenario: Apply JSON from standard input
- **WHEN** the caller runs `openscreen edit --video <video> --out <project> --json-stdin` and sends a payload on standard input
- **THEN** the CLI creates or updates the project and applies all valid effects from the payload

### Requirement: Export Edited Output
The system SHALL provide a command to export a project or direct video-plus-effect input to a rendered media file when the configured export runtime supports the requested format.

#### Scenario: Export project
- **WHEN** the caller runs `openscreen export --project <project> --out <video> --format mp4`
- **THEN** the CLI renders the project effects into the output video or returns a clear unsupported-runtime error

#### Scenario: Export direct video and edits
- **WHEN** the caller runs `openscreen export --video <video> --out <video> --json '<payload>'`
- **THEN** the CLI applies the payload to an in-memory or temporary project and renders the result when export is supported
