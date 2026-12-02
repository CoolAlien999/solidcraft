# Selected small contours and command compatibility

This final step extends raykholo's Canvas to Sketch foundation with the small-detail policy developed by CoolAlien999. ChatGPT and ChatGPT Work assisted design, implementation, tests and documentation.

## Policy

An explicit `regions` selection disables the relative speck-area filter for the final trace. This lets selected small disconnected components and holes survive that filter. The interactive tool uses `regions`, so its selected details receive this policy at the chosen working resolution.

Existing `at` calls and automatic tracing retain the previous relative area threshold of 0.0004. Existing callers do not silently acquire a new tracing result. No new command parameter, global preference or saved-design field is introduced. Existing sketch geometry is unchanged.

## Limits

This change removes one relative-area rejection rule. Sampling, the existing absolute area floor, smoothing and curve fitting still apply. It does not guarantee every tiny or subpixel detail, nor exact equivalence between a pixel preview and fitted curves. Lower working resolutions can lose details before contour extraction. Parent resolution, memory and browser-blocking limitations remain applicable.

## Test derivation

The original synthetic fixture is 1000 by 500 pixels. Its relative threshold is 0.0004 × 1000 × 500 = 200 pixels. A 200 by 200 square survives, while a 6 by 6 hole and a disconnected 6 by 6 dot each have area 36 pixels, below that threshold.

The compatibility test expects one outline and no hole from the legacy `at` call, and two outlines with one hole from explicit `regions`, using the same source fixture, resolution and zero tolerance. These expectations derive from the geometry and policy rather than an adjusted golden. Execution status must be reported separately; prepared assertions do not establish a successful test run.

## Maintenance

Keep this policy at the existing contour-options boundary. Do not copy selection logic into a second tracing implementation. Maintain tests for both legacy and explicit-region calls when changing filtering, smoothing or contour fitting. No new dependency or kernel algorithm is introduced.
