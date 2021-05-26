A list of tests sorted by their statuses, from failure to info. To change a tests' status, please file [a pull request](https://github.com/dataproofer/Dataproofer/pulls) or [open a discussion](https://github.com/dataproofer/Dataproofer/discussions) to propose changing or adding statuses.

## Failures

Tests that raise serious concerns worth flagging and can throw an error with the `--exit` CLI flag

* Duplicate Rows ([source](https://github.com/dataproofer/Dataproofer/blob/dev/packages/core-suite/src/checkDuplicateRows.js))
* Integer at its SQL upper limit ([source](https://github.com/dataproofer/Dataproofer/blob/dev/packages/core-suite/src/maxInteger.js))
* Potential big integer at its SQL upper limit ([source](https://github.com/dataproofer/Dataproofer/blob/dev/packages/core-suite/src/maxBigInteger.js))
* Potential small integer at its SQL upper limit ([source](https://github.com/dataproofer/Dataproofer/blob/dev/packages/core-suite/src/maxSmallInteger.js))
* Potential summed integer at its SQL upper limit ([source](https://github.com/dataproofer/Dataproofer/blob/dev/packages/core-suite/src/maxSummedInteger.js))
* Potential missing rows at its Excel upper limit ([source](https://github.com/dataproofer/Dataproofer/blob/dev/packages/core-suite/src/numberOfRowsIs65k.js))
* Words at their SQL character upper limit ([source](https://github.com/dataproofer/Dataproofer/blob/dev/packages/core-suite/src/stringsHaveExactly255Characters.js))
* Invalid coordinates: latitudes above 90º or below -90º; longitudes above 180º or below -180º ([source](https://github.com/dataproofer/Dataproofer/blob/dev/packages/geo-suite/src/invalidLngLat.js))
* Void coordinates: 0º,0º aka in the ocean off the coast of West Africa ([source](https://github.com/dataproofer/Dataproofer/blob/dev/packages/geo-suite/src/voidLngLat.js))

## Warn

Tests that may cause problems for certain programs.

* The percentage of empty cells within columns ([source](https://github.com/dataproofer/Dataproofer/blob/dev/packages/core-suite/src/columnsContainNothing.js))
* The percentage of cells with special characters within columns ([source](https://github.com/dataproofer/Dataproofer/blob/dev/packages/core-suite/src/columnsContainsSpecialChars.js))

## Info

Tests that provide additional context provided the `--verbose` CLI flag

* The percentage of numeric cells within columns ([source](https://github.com/dataproofer/Dataproofer/blob/dev/packages/info-suite/src/columnsContainNumbers.js))
* The percentage of cells with letters within columns ([source](https://github.com/dataproofer/Dataproofer/blob/dev/packages/info-suite/src/columnsContainStrings.js))
* Outliers are numbers more than three median absolute deviations from the median ([source](https://github.com/dataproofer/Dataproofer/blob/dev/packages/stats-suite/src/medianAbsoluteDeviationOutliers.js))
* Outliers are numbers more than three standard deviations from the mean ([source](https://github.com/dataproofer/Dataproofer/blob/dev/packages/stats-suite/src/standardDeviationOutliers.js))