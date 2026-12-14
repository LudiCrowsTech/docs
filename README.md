# LudiCrows Tech documentation

Public user guides for LudiCrows Tech tools, served with GitHub Pages at
<https://ludicrowstech.github.io/docs/>.

| Product | Guide |
| --- | --- |
| LCT Modern Outliner (Unreal Engine) | <https://ludicrowstech.github.io/docs/lct-modern-outliner/> |

## Layout

- `index.html`: the list of guides.
- `<product-slug>/index.html`: the guide of one product, copied from `Docs/<Product>_Guide.html` of the product
  repository at its release tag. The copy only adds a viewport tag and a screen-width rule for reading in a browser.
- Images and other files of a guide go in its product folder. Git LFS files are not served by GitHub Pages.

## Updating a guide

Copy the guide HTML of the released version into the product folder, keep the two added lines, then commit
`docs: update <product> guide to vX.XX.XX` and push. Pages publishes `main` within a few minutes.

Copyright © 2026 LudiCrows Tech. All rights reserved.
