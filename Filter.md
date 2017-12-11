
## Contents
1. [Outline](#outline)
1. [Method Summary](#method-summary)
1. [Filter Types](#filter-types)
   1. [Time-Related Filter](#time-related-filter)
   1. [Threshold-Related Filter](#threshold-related-filter)

## Outline
For data filtering we provide the abstract ``Filter`` class. Filters can be registered at processing services like the DataSlicer and have to extend the Filter class. Multiple filters are combined with the logical "and" paradigm. As shown in the figure below, filters take a data array together with options. The filter will delete not matching data from the array and returns it together with a list of time spans where continuous data is present (this could be used to find the data in the complete array again). 
[[images/filter_block.jpg|alt=Filter]]

## Method Summary
|Method|Description|
|---|---|
|FilterType **getType**()|Returns the Subclasses' corresponding FilterType|
|boolean **matchesFilterParameters**(VaultEntry entry)|Returns true if ``entry`` matches the Subclasses' specific filtering behaviour|
|FilterResult **filter**(List<VaultEntry> data)|Returns a ``FilterResult``, consisting of a list of matching ``VaultEntry`` and a list of time spans. Uses the Subclasses' ``matchesFilterParameters(VaultEntry entry)`` for the filtering process.|


## Filter Types

### Time-Related Filter
This kind of filters are used to find a time point or a time span where some kind of event happened or some kind of data is available or not available. For instance, if you want to check the basal insulin rate you search for time spans where no bolus is given. Filters of the time point type should provide a margin option enable data observation around the found point.  

**See also:** [DateTimePointFilter](#), [DateTimeSpanFilter](#), [TimePointFilter](#), [TimeSpanFilter](#)
[[images/time_filter.jpg|alt=Filter]]  

### Threshold-Related Filter
This kind of filter are used to find data over or under a certain threshold.  

**See also:** [ThresholdFilter](https://github.com/tiweGH/OpenDiabetes/wiki/ThresholdFilter), [OverThresholdFilter](https://github.com/tiweGH/OpenDiabetes/wiki/ThresholdFilter#subclasses), [UnderThresholdFilter](https://github.com/tiweGH/OpenDiabetes/wiki/ThresholdFilter#subclasses)
[[images/threshold_filter.jpg|alt=Filter]]