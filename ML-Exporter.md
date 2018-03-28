The Machine Learning Exporter creates a CSV File from a list of BucketEntries.
## Contents
1. [ML Exporter](#ml-exporter)
1. [Export format](#export-format)
## ML Exporter
The main purpose of the ML Exporter is to export a csv file containing training data for Machine Learning approches. The results of this Exporter won't be dispylayed in the GUI.  
As an input the Exporter accepts a list of bucket entries which is already preprocessed (by the BucketProcessor) so it contains all relevant information from the raw data (i.e. VaultEntries). It gathers the header informations from the ARRAY_ENTRIES_AFTER_MERGE_TO-HashMap within the BucketEventTriggers class, adds an index number and writes the informations from the input list line by line into the csv file.  
The ML Exporter does not filter the input data. Limitations like time spans, thresholds or other filters have to be applied in a previous step within the BucketProcessor. For more informations on the preprocessing part read the Wiki article on [Buckets](https://github.com/tiweGH/OpenDiabetes/wiki/Buckets).

#### Export Format
The exported csv file contains all machine learning relevant Vault Entry Types and their values at each time point. A 1 or 0 indicates if the respective Vault Entry Type is active or not. If the type has a value (i.e. Heart Rate) it is either 0 (for not active) or it the actual value is entered. 