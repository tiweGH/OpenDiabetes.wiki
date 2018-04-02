The Combination Filter combines two different filters for great flexibility and complex processing. 
## Contents
1. [Combination Filter](#combination-filter)
1. [How to use](#how-to-use)
1. [Important Notes](#important-notes)
1. [Exemplary behavior](#exemplary-behavior-of-some-combined-filters)

## Combination Filter
The combination filter offers the ability to combine two different filters. Therefore a second filter uses the result of the previous filter (or result) and applies the method "update()" on the original and complete dataset.
With this approach it is possible to combine two different types of filters and achieve a correct result. <p>
Example:<br>
 A user wants to observe timespans around all `GLUCOSE_CGM `entries in a given dataset. The first filter would be a type-filter to extract the `GLUCOSE_CGM `entries. The second filter would be a timespan-filter that returns timespans around all found `GLUCOSE_CGM `entries.<br>
In Code:

        new CombinationFilter(
	        new CombinationFilterOption(
		        givenDataset,             //can be a DatasetMarker
		        new VaultEntryTypeFilter(
			        new VaultEntryTypeFilterOption(VaultEntryType.GLUCOSE_CGM)), 
		        new TimePointFilter(
			        new TimePointFilterOption(X*, timeMarginInMinutes))));


_(*Note that "X" has to be a valid LocalTime, which won't be used and will be updated in the CombinationFilter for each GLUCOSE_CGM  entry)_


## How to use
To use the combination filter an Option class needs to be created first. 
Parameters are:
- Dataset or a [DatasetMarker](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/DatasetMarker.html) Object
- Filter #1 (optional. If no filter is defined the previous result will automatically be used)
- Filter #2
Once the Option class is set, the combination filter can be created by using the Option class.

For further information see: [CombinationFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/CombinationFilter.html), [CombinationFilterOption](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/options/CombinationFilterOption.html),

## Important Notes
Consider that the order of the applied Filters is relavant. Filters that are not commutative.

## Exemplary behavior of some combined Filters
Assume that 'X' is the result list after the first filter.

Filter 2 | Behavior
---------|---------
AndFilter | see respective internal Filter
DateTimePointFilter | filters around timepoints of all entries in X
NegateFilter | see respective internal Filter
OrFilter | see respective internal Filter
PositionFilter | see respective internal Filter
QueryFilter | see respective internal Filter
TimePointFilter | filters around relative timepoints of all entries in X
TimeGroupFilter | filters by type-groups of all entries in X
VaultEntryTypeFilter | filters by all types of all entries in x