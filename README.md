# Field Atlas · 3D models

168 textured GLBs, including trees, groundcover, boulders, coastal rocks and outdoor props. Several GLBs contain multiple specimens.

[Viewer file](docs/index.html) · [GitHub Pages viewer](https://tbenitz.github.io/Photoreal-Nature-3D/) · [Asset catalog](catalog/) · [Credits](credits/)

![3D models viewer](preview.jpg)

## Open the viewer

On GitHub, open [docs/index.html](docs/index.html), select **Download raw file** and open the saved HTML in Chrome. The viewer bundles its thumbnails and libraries. It needs an internet connection to fetch the selected asset from this public repository.

To publish the viewer, go to [Settings → Pages](https://github.com/tbenitz/Photoreal-Nature-3D/settings/pages), choose **Deploy from a branch**, select **main** and **/docs**, then save. The Pages link and the tabs for the other collections work once their sites are published. Only the small viewer belongs in the published folder.

## Explore

Search by name, creator or tag, filter by pack, or select a thumbnail. Use the left and right arrow keys to step through results. Press **R** to reset or **F** for full screen. The address ends in the selected asset ID so you can bookmark it.

Drag to orbit, scroll or pinch to zoom, and right-drag to pan. Rotate spins the model and Wireframe reveals its triangles. Save GLB downloads the standalone model with its embedded textures.

## Packs

| Collection | Assets | Files and provenance |
| --- | ---: | --- |
| 01 Woodland | 63 | [JSON](catalog/01-Woodland.json) · [Sources](credits/01-Woodland.md) · [SHA-256](checksums/01-Woodland.sha256) |
| 02 Rock and Coast | 33 | [JSON](catalog/02-Rock-and-Coast.json) · [Sources](credits/02-Rock-and-Coast.md) · [SHA-256](checksums/02-Rock-and-Coast.sha256) |
| 03 Outdoor Props | 72 | [JSON](catalog/03-Outdoor-Props.json) · [Sources](credits/03-Outdoor-Props.md) · [SHA-256](checksums/03-Outdoor-Props.sha256) |

## Use the assets

The file paths in each catalog are relative to the repository root. An example is [glbs/jacaranda_tree.glb](glbs/jacaranda_tree.glb). To use it from a browser, prepend `https://raw.githubusercontent.com/tbenitz/Photoreal-Nature-3D/main/` to the path. For production, copy the assets you need into your project or pin the URL to a commit.

Each asset is [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). The credits include the original authors, source URLs and preparation notes. The embedded Three.js library retain their MIT notices in the HTML. The collection is independently compiled.

To verify a local checkout, run `cat checksums/*.sha256 | sha256sum -c -` from the repository root.

## Related collections

- [Photoreal-Terrain-PBR](https://github.com/tbenitz/Photoreal-Terrain-PBR)
- [Photoreal-Skies-HDRI](https://github.com/tbenitz/Photoreal-Skies-HDRI)
