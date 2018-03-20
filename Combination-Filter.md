
## Contents
1. [Combination Filter](#combination-filter)
1. [How to use](#how-to-use)
1. [Important Notes](#important-notes)


## Combination Filter
The combination filter offers the ability to combine two different filters. Therefore a second filter uses the result of the previous filter (or result) and applies the method "update()" on the original and complete dataset.
With this approach it is possible to combine two different types of filters and achieve a correct result. Example: A user wants to observe timespans around all GLUCOSE_CGM entries in a given dataset. The first filter would be a type-filter to extract the GLUCOSE_CGM entries. The second filter would be a timespan-filter that returns timespans around all found GLUCOSE_CGM entries. 


## How to use
To use the combination filter an Object file needs to be created first. 
Parameters are:
- Dataset
- Filter #1 (optional. If no filter is defined the previous result will automatically be used)
- Filter #2
Once the Option file is set the combination filter can be created by using the Option file

## Important Notes
Consider that the order of the applied Filters is relavant. Filters that are not commutative.