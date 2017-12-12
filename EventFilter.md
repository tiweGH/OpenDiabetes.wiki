This kind of filters checks entries for a specific ``VaultEntryType`` and, depending on subclass, aditional conditions.

## Classes
1. [EventFilter](#eventfilter)
1. [EventPointFilter](#eventpointfilter)
1. [EventTimePointFilter](#eventtimepointfilter)
1. [EventSpanFilter](#eventspanfilter)

### EventFilter
Only checks the given ``VaultEntry``'s ``VaultEntryType``

### EventPointFilter
Searches for entries with a value in a certain range.

### EventTimePointFilter
Searches for entries wich lie in a certain range around a given time point.

### EventSpanFilter
Searches for entries wich lie between two given time points.




