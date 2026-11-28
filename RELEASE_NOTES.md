# Elden Ring Native PostFX 1.0.1

Preserves all three effect settings and updates the Rust build and release packaging. In Liurnia of the Lakes on App 1.17.2 / Calibrations 1.17.3 with The Convergence 3.0.4.1, 4K screenshot comparisons confirmed removal of chromatic aberration, vignette and sharpening at the tested location.

Extract the entire EldenRingPostFX/ folder and open EldenRingPostFX.me3 with ModEngine3 for offline play. Edit natives/EldenRingPostFX.ini. README.txt contains the bilingual quick start, docs/ contains the full guides, and licenses/ contains the notices.

To upgrade an existing installation, replace its DLL in place and keep your INI.

The runtime and source ZIPs each have a SHA-256 sidecar. docs/BUILD_INFO.json in the runtime ZIP identifies the source revision and the DLL hash.
