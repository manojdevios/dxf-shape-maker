# iMake DXF shape maker

A single-page tool that turns simple parametric shapes into laser-ready DXF files.

**Live page:** https://manojdevios.github.io/dxf-shape-maker/

## Shapes
- Spur gear (involute, module, 20° / 14.5° pressure angle, backlash, bore / keyway / D-flat, lightening holes, mating gear)
- Elliptical gear (focus-pivot matching pair or centre pivot)
- Plate with corner holes (optional rounded corners)
- Plus shape
- Plate with hole pattern (grid, around the edge, bolt circle; round holes or slots)
- Washer / disc
- Disc with hole pattern (on a circle or grid; round holes or slots)

## Output
- R12 DXF, millimetres, all geometry on layer `CUT` (opens in RDWorks)
- Optional kerf compensation, multiple copies on a sheet
- Live preview with overall dimensions, cut length and pierce count

## Shape requests
The "Need a different shape?" form posts to a Google Apps Script web app.
Paste the web app URL into `SHEET_URL` near the top of the second `<script>` in `index.html`.

Everything runs in the browser; there is no server and nothing is uploaded.

© iMake · Hyderabad · www.imake.in
