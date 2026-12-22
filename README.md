# Source code for libraries used by Place of Art

Unmodified copies of the source code for libraries that Place of Art uses to open HEIC, CAD and JPEG 2000 files.
They belong to their authors. License texts are in the `licenses` folder. Saved on 2026-12-22.

| File | What it is | License | Original |
|---|---|---|---|
| libheif-1.23.5.tar.gz | HEIC reader | LGPL 3.0 | github.com/strukturag/libheif, tag v1.23.5 |
| libde265-1.0.15.tar.gz | Video decoder built into the HEIC reader | LGPL 3.0 | github.com/strukturag/libde265, release v1.0.15 |
| libheif-emscripten-1.23.5.tar.gz | Build files for the browser version | See the project | github.com/catdad-experiments/libheif-emscripten, tag v1.23.5 |
| libheif-js-1.23.5.tar.gz | Browser package | LGPL 3.0 | github.com/catdad-experiments/libheif-js, tag 1.23.5 |
| occt-7.6.1.tar.gz | Open CASCADE Technology, the CAD engine | LGPL 2.1 with exception | github.com/Open-Cascade-SAS/OCCT, commit d2abb6d8 |
| occt-import-js-0.0.23.tar.gz | Browser version of the CAD engine, with build scripts | LGPL 2.1 | github.com/kovacsv/occt-import-js, tag 0.0.23 |
| openjpeg-abasb75-0206e50.tar.gz | Browser version of OpenJPEG | MIT | github.com/abasb75/openjpeg, commit 0206e50 |
| openjpeg-uclouvain-6c4a29b.tar.gz | OpenJPEG | BSD 2-Clause | github.com/uclouvain/openjpeg, commit 6c4a29b |

To rebuild the browser versions:
- HEIC: put libheif in the `libheif` folder of libheif-emscripten, then follow `.github/workflows/emscripten.yml` (Emscripten 3.1.61).
- CAD: put Open CASCADE Technology in the `occt` folder of occt-import-js, then use the scripts in `tools`.

`SHA256SUMS.txt` lists a checksum for each archive, to confirm a copy is undamaged.
When Place of Art updates one of these libraries, add the matching source here and keep the old one.

The archives are attached to the [2026-12-22 release](https://github.com/daddyof3ts-cmd/place-of-art-library-sources/releases/tag/2026-12-22).
