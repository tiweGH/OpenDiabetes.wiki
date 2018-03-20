
## Contents
1. [Slicer](#slicer)
1. [Data Slicer](#data-slicer)
1. [VaultEntry Slicer](#vaultentry-slicer)
1. [Pre Processing](#pre-processing)

## Slicer
General idea of a slicer...
There are two different types of slicers.

## Data Slicer
Creates a list of SliceEntrys from a list of VaultEntry. This is particularly used by theGUI. 

## VaultEntry Slicer

## Pre Processing
Unlike filters the preprocessing methods found in the preprocessing module manipulates entries in a list or checks if a certain condition is true. 
### Clusterprocessor
The clusterprocessor creates a new dataset which consists of clusters. Clusters are the sum of vault entries within a given time span. Clusters 

### Gap remover
Removes gaps in the dataset by filling in VaultEntryType EMPTY for every missing timestamp.

### Query
Query is a control function that checks whether given filter works correctly. If erroneous behaviour is detected (like unusual high values) the whole dataset will be deleted. 