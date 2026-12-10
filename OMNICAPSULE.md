# OmniCapsule fork of 3dsrecomp

This fork is built and released by `omnicapsule-zakuro`, which bundles the `3dsrecomp` recompiler with the
`zakuro` runtime for the OmniCapsule launcher. It has no release workflow of its own.

- Upstream: [fearkov/3dsrecomp](https://github.com/fearkov/3dsrecomp).
- `main` mirrors upstream and only ever fast-forwards. `omnicapsule` (the default branch) is `main` plus
  this note and our own fix commits.
- Releases are tagged `build-<zakuro sha7>-<3dsrecomp sha7>` in `omnicapsule-zakuro`; none contain game data.
- Synced with upstream by the `omnicapsule-engines` repo. Fixes we write here should be offered upstream.
