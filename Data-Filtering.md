## Outline
For data filtering we provide the abstract Filter class. Filters can be registered at processing services like the DataSlicer and have to extend the Filter class. Multiple filters are combined with the logical "and" paradigm. As shown in the figure below, filters take a data array together with options. The filter will delete not matching data from the array and returns it together with a list of time spans where continuous data is present (this could be used to find the data in the complete array again). 

![Filter](https://raw.githubusercontent.com/OpenDiabetes/OpenDiabetesVault-engine/master/doc/filter_block.jpg)

## Filter Types

* **Time-Related Filter**: This kind of filters are used to find a time point or a time span where some kind of event happened or some kind of data is available or not available. For instance, if you want to check the basal insulin rate you search for time spans where no bolus is given. Filters of the time point type should provide a margin option enable data observation around the found point.
![Filter](https://raw.githubusercontent.com/OpenDiabetes/OpenDiabetesVault-engine/master/doc/time_filter.jpg)

* **Threshold-Related Filter**: This kind of filter are used to find data over or under a certain threshold. 
![Filter](https://raw.githubusercontent.com/OpenDiabetes/OpenDiabetesVault-engine/master/doc/threshold_filter.jpg)