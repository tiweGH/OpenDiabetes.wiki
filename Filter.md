
## Contents
1. [Outline](#outline)
1. [Method Summary](#method-summary)
1. [Filter Types](#filter-types)
   1. [Time-Related Filter](#time-related-filter)
   1. [Threshold-Related Filter](#threshold-related-filter)

## Outline
For data filtering we provide the abstract ``Filter`` class. Filters can be registered at processing services like the ``DataSlicer`` and have to extend the Filter class. Multiple filters are combined with the logical "and" paradigm. As shown in the figure below, filters take a data array together with options. The filter will delete not matching data from the array and returns the wanted data together with a list of time spans where continuous data is present (this could be used to find the data in the complete array again). 
[[images/filter_block.jpg|alt=Filter]]


For basic method summary, [see also the Filter Javadoc](https://tiwegh.github.io/OpenDiabetes/de/jhit/opendiabetes/vault/processing/filter/Filter.html)<br>
Also note, thall all relevant parameters for initialization have to be given via a FilterOption Object,<br> see [FilterOption](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/options/FilterOption.html) and its subclasses



## Filter Types

### Time-Related Filter
This kind of filter is used to find a time point or a time span where some kind of event happened or some kind of data is available or not available. For instance, if you want to check the basal insulin rate you search for time spans where no bolus is given. Filters of the time point type should provide a margin option enable data observation around the found point.  

**See also:** [DateTimePointFilter](https://tiwegh.github.io/OpenDiabetes/de/jhit/opendiabetes/vault/processing/filter/DateTimePointFilter.html), [DateTimeSpanFilter](https://tiwegh.github.io/OpenDiabetes/de/jhit/opendiabetes/vault/processing/filter/DateTimeSpanFilter.html), [TimePointFilter](https://tiwegh.github.io/OpenDiabetes/de/jhit/opendiabetes/vault/processing/filter/TimePointFilter.html), [TimeSpanFilter](https://tiwegh.github.io/OpenDiabetes/de/jhit/opendiabetes/vault/processing/filter/TimeSpanFilter.html)
[[images/time_filter.jpg|alt=Filter]]  

### Threshold-Related Filter
This kind of filter are used to find data over or under a certain threshold.  
**See also:** [ThresholdFilter](https://tiwegh.github.io/OpenDiabetes/de/jhit/opendiabetes/vault/processing/filter/ThresholdFilter.html), [OverThresholdFilter](https://tiwegh.github.io/OpenDiabetes/de/jhit/opendiabetes/vault/processing/filter/OverThresholdFilter.html), [UnderThresholdFilter](https://tiwegh.github.io/OpenDiabetes/de/jhit/opendiabetes/vault/processing/filter/UnderThresholdFilter.html)
[[images/threshold_filter.jpg|alt=Filter]]