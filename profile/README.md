![Soundskip](https://raw.githubusercontent.com/soundskip/brand/main/art/banner.png)

Soundskip is an open protocol for sharing podcast ad markers across listening apps.

Two people can download the same episode and hear ads of different lengths. A timestamp that takes one listener back to the show can make the other miss part of it. Soundskip lets each player look for the audio on either side of a marked break in its own download.

Audio stays on the listener’s device. A match identifies a possible break. The player decides whether to offer a skip.

## Build a player integration

Start with the [experimental v1 specification](https://github.com/soundskip/protocol/blob/main/v1/SPEC.md) or [run the Rust player example](https://github.com/soundskip/sdk#player-integration) with generated audio.

- [Protocol](https://github.com/soundskip/protocol) defines episode identity, annotations and matching rules.
- [SDK](https://github.com/soundskip/sdk) finds candidate breaks locally.
- [Server](https://github.com/soundskip/server) serves annotation files and supports read-only mirrors.

Soundskip doesn’t run a public marker service. Contributions of annotation data are invitation-only and limited to synthetic examples.

[Website source](https://github.com/soundskip/website) · [Logos and brand assets](https://github.com/soundskip/brand)
