The Machine Learning Exporter creates a CSV File from a list of BucketEntries.
## Contents
1. [Outline](#outline)
1. [Export format](#export-format)
## Outline
The main purpose of the ML Exporter is to export a csv file containing training data for machine learning approches. The results of this Exporter won't be dispylayed in the GUI.  
As an input the Exporter accepts a list of BucketEntrys, which have already been processed(by the BucketProcessor) so it contains all relevant information from the raw data (i.e. VaultEntrys). It gathers the header information from the ARRAY_ENTRIES_AFTER_MERGE_TO-HashMap within the BucketEventTriggers class, adds an index number and writes the information from the input list line by line into the csv file.  
The ML Exporter does not filter the input data. Limitations like time spans, thresholds or other filters have to be applied in a previous step within the BucketProcessor. For more information on the preprocessing part read the Wiki article on [Buckets](https://github.com/tiweGH/OpenDiabetes/wiki/Buckets).

#### Export Format
The exported csv file contains all machine learning relevant VaultEntryTypes and their values at each time point. A 1 or 0 indicates if the respective VaultEntryType is active or not. If the type has a value (i.e. Heart Rate) it is either 0 (for not active) or it the actual value is entered. 