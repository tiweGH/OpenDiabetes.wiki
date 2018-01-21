
## Contents
1. [Outline](#outline)
1. [Method Summary](#method-summary)
1. [Filter Types](#filter-types)
   1. [Time-Related Filter](#time-related-filter)
   1. [Threshold-Related Filter](#threshold-related-filter)
1. [Special Filter](#special-filter)
   1. [CombinationFilter](#combinationfilter)

## Outline
For data filtering we provide the abstract ``Filter`` class. Filters can be registered at processing services like the ``DataSlicer`` and have to extend the Filter class. Multiple filters are combined with the logical "and" paradigm. As shown in the figure below, filters take a data array together with options. The filter will delete not matching data from the array and returns it together with a list of time spans where continuous data is present (this could be used to find the data in the complete array again). 
[[images/filter_block.jpg|alt=Filter]]


For basic method summary, [see also the Filter Javadoc](https://tiwegh.github.io/OpenDiabetes/de/jhit/opendiabetes/vault/processing/filter/Filter.html)



## Filter Types

### Time-Related Filter
This kind of filters are used to find a time point or a time span where some kind of event happened or some kind of data is available or not available. For instance, if you want to check the basal insulin rate you search for time spans where no bolus is given. Filters of the time point type should provide a margin option enable data observation around the found point.  

**See also:** [DateTimePointFilter](https://tiwegh.github.io/OpenDiabetes/de/jhit/opendiabetes/vault/processing/filter/DateTimePointFilter.html), [DateTimeSpanFilter](https://tiwegh.github.io/OpenDiabetes/de/jhit/opendiabetes/vault/processing/filter/DateTimeSpanFilter.html), [TimePointFilter](https://tiwegh.github.io/OpenDiabetes/de/jhit/opendiabetes/vault/processing/filter/TimePointFilter.html), [TimeSpanFilter](https://tiwegh.github.io/OpenDiabetes/de/jhit/opendiabetes/vault/processing/filter/TimeSpanFilter.html)
[[images/time_filter.jpg|alt=Filter]]  

### Threshold-Related Filter
This kind of filter are used to find data over or under a certain threshold.  
**See also:** [ThresholdFilter](https://tiwegh.github.io/OpenDiabetes/de/jhit/opendiabetes/vault/processing/filter/ThresholdFilter.html), [OverThresholdFilter](https://tiwegh.github.io/OpenDiabetes/de/jhit/opendiabetes/vault/processing/filter/OverThresholdFilter.html), [UnderThresholdFilter](https://tiwegh.github.io/OpenDiabetes/de/jhit/opendiabetes/vault/processing/filter/UnderThresholdFilter.html)
[[images/threshold_filter.jpg|alt=Filter]]

## Special Filter
### CombinationFilter

The CombinationFilter is a special kind of Filter. The CombinationFilter combines two Filter on different datasets. Another of it’s special Features is, that the CombinationFilter has two lists of VaultEntry, which will be used later in the .filter method. The first list of VaultEntry is set during the Constructor, this set is the basicData. The Second list is only used during the filter. In the Constructor there will also be set two Filter (firstFilter and secondFilter). 

#### Filter mechanics
The main difference between other Filter is the Filter mechanic. At first the CombinationFilter filters the given list of VaultEntry with the firstFilter (set in the Constructor). The next step can be a little confusing. For every item of the result, from the first Filter, a new Filter gets created from the second Filter and get saved in a new list of Filters. At next there will be called the normal .filter method from the super class, which calls the matchesFilterParameters from the CombinationFilter. But the .filter method will be called with the basicData.
The matchesFilterParameter checks if the given vaultEntry is accepted by an Filter in the new created list of Filters.

#### Example:
One possible example for this Filter woud be following:

`
    	Filter firstFilter = new EventFilter(VaultEntryType.HEART_RATE);

    	Filter secondFilter = new TimePointFilter(LocalTime.MIN, 15);

    	List<VaultEntry> data = StaticDataset.getStaticDataset();

    	Filter combinationFilter = new CombinationFilter(data, firstFilter, secondFilter);

    	FilterResult result = combinationFilter.filter(data);
`

By this example the Combination Filter first searches all VaultEntries, which have the VaultEntryType = Heart_rate. After that there will searched for all VaultEntries which are in a range of 15 Minutes around an Heart_Rate event.
**See also:** [CombinationFilter](https://tiwegh.github.io/OpenDiabetes/de/jhit/opendiabetes/vault/processing/filter/CombinationFilter.html)