
## Contents
1. [Outline](#outline)
1. [Method Summary](#method-summary)
1. [Filter Types](#filter-types)
   1. [Time-Related Filter](#time-related-filter)
   1. [Threshold-Related Filter](#threshold-related-filter)
   1. [Boolean Filter](#boolean-filter)
   1. [Advanced Filter](#advanced-filter)

## Outline
For data filtering we provide the abstract ``Filter`` class. Filters can be registered at processing services like the ``DataSlicer`` and have to extend the Filter class. Multiple filters are combined with the logical "and" paradigm. As shown in the figure below, filters take a data array together with options. The filter will delete not matching data from the array and returns the wanted data together with a list of time spans where continuous data is present (this could be used to find the data in the complete array again). 
[[images/filter_block.jpg|alt=Filter]]


For basic method summary, [see also the Filter Javadoc](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/Filter.html)<br>
Also note, thall all relevant parameters for initialization have to be given via a FilterOption Object,<br> see [FilterOption](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/options/FilterOption.html) and its subclasses



## Filter Types

### Time-Related Filter
This kind of filter is used to find a time point or a time span where some kind of event happened or some kind of data is available or not available. For instance, if you want to check the basal insulin rate you search for time spans where no bolus is given. Filters of the time point type should provide a margin option enable data observation around the found point.  

**See also:** [DateTimePointFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/DateTimePointFilter.html), [DateTimeSpanFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/DateTimeSpanFilter.html), [TimePointFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/TimePointFilter.html), [TimeSpanFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/TimeSpanFilter.html)
[[images/time_filter.jpg|alt=Filter]]  

### Threshold-Related Filter
This kind of filter are used to find data over or under a certain threshold.  
**See also:** [ThresholdFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/ThresholdFilter.html)
[[images/threshold_filter.jpg|alt=Filter]]

### Boolean Filter
These Filter provide logical ["And"/conjunction](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/AndFilter.html), ["Or"/disjunction](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/OrFilter.html) and ["Negation"](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/NegateFilter.html) behavior for one or mulitple Filters.

### Advanced Filter
Combine Filter behaviour of multiple filters, or query results.<br>
If you want to create combined Filters, see [Combination Filter](https://github.com/tiweGH/OpenDiabetes/wiki/Combination-Filter)<p>
These Filters are usually non-commutative, meaning the order of executuion matters for the final result!<p>
Filters with advanced behaviour are:<br>
* [CombinationFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/CombinationFilter.html) and [CombinationFilterOption](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/options/CombinationFilterOption.html)
* [CounterFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/CounterFilter.html) and [CounterFilterOption](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/options/CounterFilterOption.html)
* [LogicFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/LogicFilter.html) and [LogicFilterOption](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/options/LogicFilterOption.html)
* [PositionFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/PositionFilter.html) and [PositionFilterOption](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/options/PositionFilterOption.html)
* [QueryFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/QueryFilter.html) and [QueryFilterOption](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/options/QueryFilterOption.html)
* [TimeClusterFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/TimeClusterFilter.html) and [TimeClusterFilterOption](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/options/TimeClusterFilterOption.html)


