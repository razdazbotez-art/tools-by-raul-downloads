# Tools by Raul downloads

## Approved 0.8.262

The 0.8.262 Beta files are promoted unchanged to Approved, replacing 0.8.261. Since 0.8.261 this adds the QC Dashboard in one WPF style throughout (including the Tables page), a Point Codes window in the same style that stays open after Zoom, and a Point Codes button on the main ribbon. The full notes are on the [0.8.262 release](https://github.com/razdazbotez-art/tools-by-raul-downloads/releases/tag/tools-by-raul-v0.8.262-beta). Mac users: use Mac Mapper 0.4.0 or later for profiles and inventories rescanned since 0.8.250.

Run `TBRUPDATE`, select **approved**, click **Check again**, then install and fully close/restart Civil 3D. Approved does not require Advanced Mode. Existing 0.8.262 Beta users already have these exact files and are not offered an equal-version reinstall.

For a first installation: [Civil 3D 2024](https://github.com/razdazbotez-art/tools-by-raul-downloads/releases/download/tools-by-raul-v0.8.262-beta/TBR-2024-v0.8.262.zip) or [Civil 3D 2026.2.2 or later](https://github.com/razdazbotez-art/tools-by-raul-downloads/releases/download/tools-by-raul-v0.8.262-beta/TBR-2026-v0.8.262.zip). Close Civil 3D, extract and run `Install-ToolsByRaulBundle.cmd`.

## Beta 0.8.262

Beta currently offers the same 0.8.262 files as Approved. Beta requires Advanced Mode.

## Previous Approved versions (retained history)

0.8.261 remains available: [Civil 3D 2024](https://github.com/razdazbotez-art/tools-by-raul-downloads/releases/download/tools-by-raul-v0.8.261-beta/TBR-2024-v0.8.261.zip) or [Civil 3D 2026.2.2 or later](https://github.com/razdazbotez-art/tools-by-raul-downloads/releases/download/tools-by-raul-v0.8.261-beta/TBR-2026-v0.8.261.zip).

0.8.250 remains available: [Civil 3D 2024](https://github.com/razdazbotez-art/tools-by-raul-downloads/releases/download/tools-by-raul-v0.8.250-beta/TBR-2024-v0.8.250.zip) or [Civil 3D 2026.2.2 or later](https://github.com/razdazbotez-art/tools-by-raul-downloads/releases/download/tools-by-raul-v0.8.250-beta/TBR-2026-v0.8.250.zip).

## Previous Approved 0.8.231 (retained history)

0.8.231 remains available: [Civil 3D 2024](https://github.com/razdazbotez-art/tools-by-raul-downloads/releases/download/tools-by-raul-v0.8.231-beta/TBR-2024-v0.8.231.zip) or [Civil 3D 2026.2.2 or later](https://github.com/razdazbotez-art/tools-by-raul-downloads/releases/download/tools-by-raul-v0.8.231-beta/TBR-2026-v0.8.231.zip).

## Previous Approved 0.8.219 (retained history)

GIS Import allows up to **2,000 returned features per service layer**, removing the former combined 2,000-feature cap. Combined limits remain 200,000 vertices and 64 MiB of response data. Known service and local size refusals show smaller-area guidance before changing existing GIS output.

Manual Coverage now checks compatible installed MapGuide coordinate methods instead of requiring one exact Civil 3D update version. The owner reports that GIS Import and Manual Coverage both work, including a GIS import of over 4,000 features, on their setup.

The updater no longer offers 0.8.219: the Approved channel now offers 0.8.262 (see above). To install 0.8.219 itself, use the files below.

For a first installation: [Civil 3D 2024](https://github.com/razdazbotez-art/tools-by-raul-downloads/releases/download/tools-by-raul-v0.8.219-beta/TBR-2024-v0.8.219.zip) or [Civil 3D 2026](https://github.com/razdazbotez-art/tools-by-raul-downloads/releases/download/tools-by-raul-v0.8.219-beta/TBR-2026-v0.8.219.zip). The original tag is retained so existing links keep working. Close Civil 3D, extract and run `Install-ToolsByRaulBundle.cmd`. Remove the old standalone Detail Enlargement bundle before installation. Civil 3D 2026 requires 2026.2.2 or later.

The legacy test migration feed remains at 0.8.205. Owner functional acceptance does not establish geographic accuracy against independent survey control or testing across all Civil 3D configurations.

## Update behavior

The updater remembers the selected channel. Beta requires Advanced Mode; disabling it switches future checks to Approved without changing the installed bundle. Automatic checks run at Civil 3D startup, at most once every 24 hours per year/channel. Manual Check again bypasses that interval. Installation requires user action; the updater waits for every AutoCAD/Civil 3D session to close. Custom checklists and configuration are preserved, with rollback available. Signed feeds and package size/hash are verified without a GitHub account or token.

See each release for its exact build, package and managed-check evidence and remaining native limits. Independent coordinate-control testing and coverage of other Civil 3D/MapGuide configurations remain pending. All downloads and checksum manifests are under [Releases](https://github.com/razdazbotez-art/tools-by-raul-downloads/releases).
