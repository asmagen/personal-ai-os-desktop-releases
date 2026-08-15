# Personal AI OS Desktop — Releases

Compiled release artifacts only. No source code lives in this repository.

The application source is maintained privately at
[asmagen/personal-ai-os-desktop](https://github.com/asmagen/personal-ai-os-desktop).
This repo exists solely so the in-app updater can fetch signed release
artifacts without requiring authentication — GitHub does not serve release
assets from private repositories to unauthenticated requests.

Every release here is built and signed by the private repo's own CI
pipeline. The updater verifies each downloaded artifact's signature against
a public key baked into the app before installing it — this repo being
public does not change what the app will accept as a valid update.
