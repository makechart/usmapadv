# Change Logs

## v0.0.4

 - add `styles`: style presets for the makechart style panel - default, classes ( quantile, 5 steps ), diverging ( quantile, centered at the median ), cartogram, bubble and 3d ( lower columns, log heights, quantile colors, no labels ). they are config only, so they work on maps of every level
 - add `extrude.scale` ( linear / sqrt / log ) and `extrude.zero` ( heights start at 0, or at the lowest value )
 - speed up pushing bubbles apart ( grid buckets instead of comparing every pair ): bubble mode with every county ( usmapadv, about 3,100 ) took about 7s to draw and froze the editor, now about 0.6s. bubble positions change slightly, snapshots updated
 - speed up cartogram with more than 600 lower-level regions ( e.g. every county, which took about 40s ): distort by the upper level ( states ) instead, the lower level moves along
 - fix bug: in bubble mode, bubbles pushed apart could go outside the chart ( e.g. the national map ). the view now fits the bubbles as well as the map. snapshots updated
 - speed up cartogram with more than 600 lower-level regions ( e.g. every county, which took about 40s ): distort by the upper level ( states ) instead, the lower level moves along


## v0.0.3

 - fix bug: categories took colors in region code order. they now take colors in the order they first appear in the data ( the legend order is unchanged ). palette tags still decide the colors of the tagged items. snapshots updated
 - speed up cartogram with more than 600 lower-level regions ( e.g. every county, which took about 40s ): distort by the upper level ( states ) instead, the lower level moves along


## v0.0.2

 - specify the `@makechart/base` version in `extend` ( `^0.2.2` ), instead of always loading the latest base ( main )


## v0.0.1

 - initial release, ported from `@makechart/twmapadv` v0.0.7
 - levels `nation` ( state / county ) and `state/<USPS|name|FIPS>` ( county ), maps built by `tool/map.js` from the Census cartographic boundary files
 - sample data from the Census population estimates ( `tool/sample.js` )
 - add `label.fit`: hide names that don't fit in their region
