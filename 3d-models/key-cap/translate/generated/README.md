# Kachi Button translation keycap legends

Created from the supplied `intro.svg`, `ja.svg`, and `en.svg` artwork on September 22, 2026.

Each design contains **one connected white solid body**, consisting only of lettering. No keycap shell or backing plate is included. The original SVG proportions and lettering layout are retained.

| Legend | Overall width × height | Region heights, left to right | Intended keycap |
| --- | --- | --- | --- |
| Intro | 19.00 × 7.12 mm | I: 4 mm; nt: 3 mm; r: 2 mm; o!: 1 mm | 25 × 18 mm |
| JA | 16.96 × 11.50 mm | J: 2 mm; A: 3 mm | 25 × 18 mm |
| EN | 16.88 × 11.50 mm | E: 3 mm; N: 2 mm | 25 × 18 mm |

Intro is fitted to the supplied `no-text-keycap-small-3pcs.3mf` along with JA and EN. Its XY dimensions were reduced while preserving its specified Z heights.

All designs are centered at the XY origin with a flat bottom at Z=0. To place them on the existing 10 mm-high keycaps, align their XY centers and raise the legends by 10 mm. Export scale is millimeters. STL has no color; assign white filament. The 3MF and Fusion files retain the white appearance.

Fusion location: `HAPT Lab / Kanata / kachi-button / keycap-translate`.

## Geometry details

The original 0.0285 mm gap before final XY resizing between Intro's I and neighboring artwork was locally closed at the internal seam using a approximately 0.49 mm diameter, 2 mm high joining region. This produces one connected body while preserving the exterior silhouette. A second 0.10 mm diameter internal patch removes a point contact at the nt/r seam identified by the mesh-manifold check. SVG color regions define the elevation boundaries; the final appearance is uniformly white.

## Files and verification

- `.f3d`: editable Fusion archive with SVG sketches, extrusions, scaling, centering, and joining features.
- `.step`: solid CAD exchange file.
- `.3mf` and `.stl`: printable single-body meshes.
- `.png`: Fusion viewport preview.
- `verification.json`: final CAD dimensions, region heights, body/lump counts, and feature health.
- `mesh-verification.json`: closed-edge and mesh-connectivity tests, final height checks, and clearance from the existing keycap top perimeter.

The final models are tested against the CAD and mesh geometry. Physical print and attachment fit have not been tested.

All three 3MF exports passed closed-edge, connected-mesh, and requested-height checks. Minimum clearance from the supplied small keycap top perimeter is 0.98 mm for Intro and 1.23 mm for JA and EN.
