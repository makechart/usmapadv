# Change Logs

## v0.0.3

 - fix bug: categories took colors in region code order. they now take colors in the order they first appear in the data ( the legend order is unchanged ). palette tags still decide the colors of the tagged items. snapshots updated


## v0.0.2

 - specify the `@makechart/base` version in `extend` ( `^0.2.2` ), instead of always loading the latest base ( main )


## v0.0.1

 - initial release, ported from `@makechart/twmapadv` v0.0.7
 - levels `nation` ( state / county ) and `state/<USPS|name|FIPS>` ( county ), maps built by `tool/map.js` from the Census cartographic boundary files
 - sample data from the Census population estimates ( `tool/sample.js` )
 - add `label.fit`: hide names that don't fit in their region
