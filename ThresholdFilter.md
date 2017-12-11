This kind of filter is used to find data over or under a certain threshold.

## Contents
1. [Method Summary](#method-summary)
1. [Subclasses](#subclasses)

## Method Summary
|Method|Description|
|---|---|
|boolean **checkThresholdCombination**(VaultEntryType GenericType, FilterType availabledatatype, FilterType TH)|Checks if the given parameters are a valid combination; e.g. only BASAL_\*, only BOLUS_\*, only GLUCOSE_\*, etc|

## Subclasses  
### OverThresholdFilter  
|Method|Description|
|---|---|
|boolean **matchesFilterParameters**(VaultEntry entry)|Returns true if ``checkThresholdCombination()`` is true and the ``value`` of ``entry`` is **_greater_** than the filter's ``thresholdValue``|

### UnderThresholdFilter  
|Method|Description|
|---|---|
|boolean **matchesFilterParameters**(VaultEntry entry)|Returns true if ``checkThresholdCombination()`` is true and the ``value`` of ``entry`` is **_less_** than the filter's ``thresholdValue``|
