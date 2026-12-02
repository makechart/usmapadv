# Change Logs

## v0.0.3

 - fix bug: without palette tags, the 5 position bands got interpolated colors that changed with the number of items, because names had taken the palette colors first. the bands now use the first 5 palette colors; with tags, colors are assigned to names in order on every draw ( also when only the palette changes ). refresh the lock ( @plotdb/chart 3.19.0: names skip colors reserved by tags ). palette tags still decide the colors of the tagged items. snapshots updated


## v0.0.2

 - specify the `@makechart/base` version in `extend` ( `^0.2.2` ), instead of always loading the latest base ( main )


## v0.0.1

 - initial release, ported from `@makechart/twmapadv` v0.0.7
 - levels `nation` ( state / county ) and `state/<USPS|name|FIPS>` ( county ), maps built by `tool/map.js` from the Census cartographic boundary files
 - sample data from the Census population estimates ( `tool/sample.js` )
 - add `label.fit`: hide names that don't fit in their region
