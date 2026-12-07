# Joinery & Shop website

`index.html` is a single self-contained page: open it in a browser, no build step.

- Every cut list in `workbenches/` and `tables/` is embedded in the page and shown as its own 3D exploded-parts view (three.js r128 from cdnjs), with the full cut list table and a catalogue of front elevations.
- To add a piece: put its CSV in the `CSV` object in the page script and add an entry to `ITEMS` with a `layout` that places each part (positions, sizes and explode offsets in mm).
- Shop name and contact details are placeholders. The enquiry form does not send anything yet.
