# BasePointRelayBerth

[配布ZIPをダウンロード](./BasePointRelayBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

### Rebase OpenType BASE Format2 contour-point references after reordering glyph contours

A simple static TrueType glyph may keep precisely the same geometry while contour order and start points change. OpenType BASE Format2 refers to a glyph's contour point by index. Leaving that index untouched can select an entirely different physical point, even when a fallback-only layout API and normal glyph drawing appear unchanged. BasePointRelayBerth finds exact directed cyclic contour correspondences, minimizes point-index changes subject to locked references, and builds a repaired canonical TTF only after native checks.

## Offline use
Python 3.10+, fontTools, Pillow, installed FreeType/HarfBuzz shared libraries, Inkscape and Fontconfig. Tested Linux FT 2.13.3, HB 10.2.0, Inkscape 1.4, Pillow 13, fontTools 4.61.4. No account/network/paid component. ReportLab only for overview regeneration.

    python3 font_bridge.py examples/main/manifest.json my-result
    python3 font_bridge.py examples/locked-impossible/manifest.json held-result
    python3 font_bridge.py examples/main/manifest.json bound-result --source examples/main/result/source.ttf

Fresh destination only. Source and manifest unchanged. Existing source accepted only when full TTF bytes equal the tool's canonical source from the manifest; not a general font editor. For a valid declared font, source.ttf and plan.json are generated. Mathematical HOLD has no target. Native HOLD retains source, plan, diagnostics and receipt, removes verified.ttf. Execution/validation error has no completed folder. The file stale-do-not-use.ttf is intentionally incorrect when old BASE indices become stale; never install or use it as a production font. It is included as an explicit diagnostic, not a second verified font.

## Supported declaration
Manifest keys: id (ASCII letters/digits beginning with a letter, 1..24 chars), glyphs (1..16 entries), axes (h and/or v). Each glyph has unique id, integer horizontal width 200..2000, source and target contour lists. Contours 1..6, each 3..8 distinct on-curve integer [x,y] points in -1000..1500; nonzero signed area. Target may reorder contours or cyclically rotate start points, preserving winding and every vertex. Whole identical contours may repeat; direction reversal, changed vertices, insertion or deletion are outside the exact relation and hold. No off-curve points, instruction program, composites, variable data, GSUB/GPOS, glyph name/order change or arbitrary input font. Synthetic cmap maps declarations to letters from A; Z is a sentinel. Font UPEM 1000, fixed metrics/name. Actual raw TTF checks protect unrelated tables and head except checksum.

Each axis:
    {"tags":["hang","romn"],"scripts":[
       {"tag":"latn","default":"romn","coords":{
          "hang":{"format":1,"coord":650},
          "romn":{"format":2,"coord":0,"glyph":"Tower","point":0,"lock":false}
       }}
    ]}

Tags sorted unique among hang,icfb,icft,ideo,idtp,math,romn; 1..8 scripts each axis, exact four ASCII alphanumeric script tags. Each default is a member and each script defines all axis tags. Coordinates signed integers -2000..2000. Format1 is untouched. Format2 contains fallback coordinate, reference glyph, zero-based source flattened contour point index, and boolean lock (index must not change). Coordinates, glyph IDs, script/default/tag and all other records are preserved; only point indices are repaired. No MinMax/FeatMinMax, language-specific extents, Format3 device/variation, other tables or scripts. Source coordinate fallback may intentionally differ from physical point in synthetic diagnostics; this tool preserves both and does not repair inconsistent typographic metrics.

## Exact relation and objective
For any source contour, candidate target contour must have equal directed cyclic sequence of points. Complete one-to-one contour bijections with cyclic rotations generate a full flattened point permutation. Locked Format2 records require source index to remain the same. Minimize (1) number of Format2 reference records whose index changes, (2) sum of absolute index changes, (3) lexicographically smallest full old-index→new-index permutation. Per-glyph constraints are independent. Since every contour has distinct points, at most one valid cyclic shift per contour pair and at most 6! bijections. Whole duplicated contours can create genuine ambiguity; feasible_maps records that count. No inferred identity beyond this exact contour equivalence model.

## Native gates
- fontTools reads actual BASE tables and glyph point/contour arrays in both emitted fonts. Unrelated raw SFNT tables match, head apart from checksum matches, cmap and widths preserved.
- Native FreeType NO_SCALE/NO_HINTING/NO_BITMAP reads actual point coordinates and contours; full point permutation, raw reference equality, glyph metrics and HB shaping with sentinel checked. FreeType default scaled outline references also checked at 16/32/64 ppem in 26.6 units, exact equality.
- Native HB baseline queries at scale1000/2000 for both directions and all explicit script/tag records, on source, repaired and stale TTFs. Installed HB returns fallback coordinate even for Format2; intentionally stale references demonstrate why this alone is insufficient. No point-aware BASE consumer conformance claimed.
- Pillow native FreeType glyph drawing at 32/64/111 ppem: mask bytes, bounds and advance exact. Inkscape actual isolated Fontconfig specimen source/candidate RGB exact. No claim of testing BASE point use in Inkscape.
- Any scaled point/raster difference holds the candidate despite mathematical repair. This is not proof of arbitrary ppem, font hinting, all rendering engines or typography baseline alignment.

## Results
Six fixed examples: four approved, two mathematical HOLD (locked index cannot be preserved / reversed contour). Main 3 glyphs, 19 points, 8 Format2 edits; stale point indexes select eight wrong physical points while native HB fallback queries remain equal. Duplicated contours have two feasible maps in main Twin. Locked feasible / no-change preserve protected index. Fallback-divergence deliberately encodes different numeric coordinates to show the two channels.
28 additional native calibrations: 34 total, 17 approved, 16 mathematical HOLD, 1 native HOLD. Approved 170 FT raw point pairs, 65 BASE physical references, 195 scaled FT reference pairs, 162 HB fallback triples (two scales per explicit record), 57 Pillow glyph mask pairs and 2,736,000 Inkscape whole RGB pixel pairs exact. 54 stale reference mismatches invisible to HB; 54 fallback numbers differ from the relevant physical point coordinate (deliberate calibration data). In one HOLD, all raw points and mapped references agree but one FT point at all three scaled sizes differs and 58 Pillow raster samples change; Inkscape still renders identical. No final TTF for that case. Source binding succeeds; changed source and occupied destination refused. Independent directed-adjacency exhaustive oracle: 526 cases / 528 glyph cases / 16,124 contour bijections / 684 feasible maps / 2,095 Format2 reference records, 274 candidates and 252 holds; all minimum costs and maps agree.

Different from IupRebaseBerth (gvar/IUP), CompositeOffsetBerth (component offsets), LigatureAnchorBerth (GPOS), MetricBranchBerth (USE_MY_METRICS), VorgAlignBerth (CFF vertical origin). This is static BASE Format2 index repair, not font metric redesign.

    bash tests/verify_release.sh /path/to/new-verification-folder

Includes original synthetic examples, native diagnostics, MIT, README.ja.md, SOURCES.md and overview.pdf. Other renderers, point-aware BASE layout clients, complex outlines, arbitrary fonts, and real projects untested.
