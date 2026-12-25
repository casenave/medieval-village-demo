# Medieval Village - Unreal Engine WASM Demo

- Public URL: https://casenave.github.io/medieval-village-demo/
- Current build: T08.13b Playable Village (WebGPU sky fix, Forward and Deferred tiers), published by T08.14.
- Source stage: `C:/UEBuild/T0813_PlayableVillage_Wasm/T0813b_archive/Wasm` (UE 5.9.0, Shipping).
- Deployment: `.github/workflows/deploy.yml` publishes `Wasm/` with GitHub Pages. The workflow restores uncompressed files from Brotli siblings, verifies manifest/cache/part SHA-1 integrity, enables the existing `sw.js` isolation fallback (`ue-sw-isolation=1`) and deploys `.nojekyll` with the Pages artifact.
- Storage strategy: `Wasm/** -text` preserves exact staged bytes. Files too large for GitHub's 100 MiB per-file limit are stored compressed (`.br`) or split into `wasm-cache.json` `"parts"` (`.ucas.part0..2`) and reassembled by the existing service worker/data-cache pipeline. No Git LFS, no custom host headers.
- Rollback: revert the T08.14 deployment commit (or checkout the previous published commit `82ec5ed`) and push to `main`; no force push required.
