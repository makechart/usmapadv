# Change Logs

## v0.0.7

 - the color bar's cell widens to fit its labels, so long ones ( a value with its unit, e.g. `9.03k人/km²` ) are no longer cut off on the right


## v0.0.6

 - add `inset` ( on by default ): on the nation map, Alaska, Hawaii and Puerto Rico ( already drawn moved near the lower 48 ) get a frame with their name. turning it off only removes the frames; frames are not drawn in 3d, cartogram mode or when zoomed in. the map is fitted so frames and names stay in view
 - names near the edge of the chart are pushed inward instead of being cut off
 - test: `nation:inset-off`. snapshots updated ( every map gets an empty `<g class="inset">` )
 - `palette` declares `inactive` rules for the editor: when regions are colored by value ( `color-by` value, or auto with a value field ) and not drawn as pies, the palette has no effect and the editor points to `heat.sequential` / `heat.diverging` instead

## v0.0.5

 - fix bug: rings that topojson pads to 4 points end with the same point object as they start, which was rescaled twice and flew off - long stray edges on some regions ( e.g. the nation map with counties ). snapshots updated


## v0.0.4

 - add `styles`: style presets for the makechart style panel - default, classes ( quantile, 5 steps ), diverging ( quantile, centered at the median ), cartogram, bubble and 3d ( lower columns, log heights, quantile colors, no labels ). they are config only, so they work on maps of every level
 - add `extrude.scale` ( linear / sqrt / log ) and `extrude.zero` ( heights start at 0, or at the lowest value )
 - speed up pushing bubbles apart ( grid buckets instead of comparing every pair ): bubble mode with every county ( usmapadv, about 3,100 ) took about 7s to draw and froze the editor, now about 0.6s. bubble positions change slightly, snapshots updated
 - speed up cartogram with more than 600 lower-level regions ( e.g. every county, which took about 40s ): distort by the upper level ( states ) instead, the lower level moves along
 - fix bug: in bubble mode, bubbles pushed apart could go outside the chart ( e.g. the national map ). the view now fits the bubbles as well as the map. snapshots updated


## v0.0.3

 - fix bug: categories took colors in region code order. they now take colors in the order they first appear in the data ( the legend order is unchanged ). palette tags still decide the colors of the tagged items. snapshots updated


## v0.0.2

 - specify the `@makechart/base` version in `extend` ( `^0.2.2` ), instead of always loading the latest base ( main )


## v0.0.1

 - initial release, ported from `@makechart/twmapadv` v0.0.7
 - levels `nation` ( state / county ) and `state/<USPS|name|FIPS>` ( county ), maps built by `tool/map.js` from the Census cartographic boundary files
 - sample data from the Census population estimates ( `tool/sample.js` )
 - add `label.fit`: hide names that don't fit in their region
