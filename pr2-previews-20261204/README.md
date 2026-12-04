# Canvas to Sketch PR2: colour previews

Fresh captures from the proposed PR2 extraction on official main d1c9e86d01594f73edcd0bfcfa1377bca094090a (SolidCraft 0.55), including merged PR1. These images show PR2 only, with the shared tolerance slider preserved. Captured from an isolated Windows DX12 session using the existing synthetic example; they are not screenshots of the complete six-step proposal.

1. `01-image.png`: the synthetic reference image, before opening Trace Region.
2. `02-context-menu.png`: the existing Trace Region entry.
3. `03-dialog.png`: the unchanged 20% initial shared tolerance, before selecting regions.
4. `04-3-regions.png`: three regions with matching colour previews at 4%.
5. `05-4-regions.png`: a fourth selection inherits 4%.
6. `06-5-regions.png`: five selections inherit the same shared tolerance.
7. `07-shared-tolerance.png`: changing the shared slider to 12% updates every selected region; choosing a numbered row only changes its highlight.
8. `08-small-window.png`: the same card at 800 x 600. Other captures are 1280 x 720.
9. `09-remove-region.png`: the second region is removed while the shared tolerance remains 12%.
10. `10-trace-result.png`: Trace creates one sketch from the remaining regions. Existing small-contour filtering still applies; a tiny preview detail is not guaranteed to yield a separate final curve.

The preview extends raykholo's Canvas to Sketch work. Contribution: CoolAlien999, with assistance from ChatGPT and ChatGPT Work. These are review media only, not application assets or a release package.
