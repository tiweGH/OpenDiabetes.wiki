
## Contents
1. [Outline](#outline)
1. [BucketEntry](#method-summary)
1. [BucketEventTriggers](#BucketEventTriggers)
1. [How To](#how-to)
   1. [Run Process](#run-process)

## Outline
BucketEntry is a data type that is needed for converting VaultEntryTypes to a format suitable for machine learning purposes. It holds all relevant and implicit information that is inside a list of VaultEntrys. Since various Vault Entrys influence each other (for example in terms of act times) it is necessary to create a more comprehensive data type capable of modelling these characteristics as they are needed for the machine learning processes. Please see the image below to get a rough overview of the transformation process. For a more detailed description of this process go to the "How To" part in this article. 
![](https://github.com/tiweGH/OpenDiabetes/blob/master/docs/BucketProcessor_small_color.png)

## BucketEventTriggers
The BucketEventTriggers class gathers many different lists containing VaultEntryTypes. The lists are represended as key, value pairs in hashmaps. All these lists are needed for different preprocessing steps.

## How To
#### Run Process
To start processing call the function runProcess() from the BucketProcessor class.
The following will give a summary of the executed steps: 
- create a list of BucketEntrys out of the given list of VaultEntrys
	- there is atleast one BucketEntry per timestamp starting with 
	  the timestamp of the first VaultEntry and ending with the 
	  timestamp of the last VaultEntry
- set and update all the data inside the BucketEntrys
- remove all unneeded bucketEntry
	- after this the list of BucketEntrys will only have one 
	  BucketEntry per timestamp containing all the needed data
- compute all needed values and merge all values that need to be merged
- set up data for interpolation
- run the interpolation
- create a list of FinalBucketEntrys according to the wanted BucketEntry
  size 
	- FinalBucketEntrys only contain data that relevant for the ML

![](https://github.com/tiweGH/OpenDiabetes/blob/master/docs/ODV_BucketProcessor_wiki_color_white_BG.png)