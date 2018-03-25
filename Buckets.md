
## Contents
1. [Outline](#outline)
1. [BucketEntry](#method-summary)
1. [BucketEventTriggers](#BucketEventTriggers)
   1. [xxx](#xxx)
1. [BucketProcessor](#filter-types)
   1. [xxx](#xxx)
   1. [xxx](#xxx)

## Outline
BucketEntry is a data type that is needed for converting Vault Entry Types to a format suitable for machine learning purposes. It holds all relevant and implicit information that is inside a list of VaultEntrys. Since various Vault Entrys influence each other (for example in terms of act times) it is necessary to create a more comprehensive data type capable of modelling these characteristics as they are needed for the machine learning processes. 


## BucketEventTriggers
The BucketEventTriggers class gathers many different lists containing VaultEntryTypes. The lists are represended as key, value pairs in hashmaps. All these lists are needed for different preprocessing steps and appear mostly within the BucketProcessor_runable class.

## BucketProcessor
The BucketProcessor class ... is huge!