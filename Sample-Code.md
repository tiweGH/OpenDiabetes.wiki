# Outline
With this article we provide you with a few examples that should get you started with creating a complex filter. 

# Example 1
Find all entries with an CGM Value greater than 180 with no Meal Event three hours before or after. 



    List<Filter> filters = new ArrayList<>();

    public BolusGreater180NoMeal3h(List<VaultEntry> data, VaultEntryTypeGroup group, int absenceMargin, double value) {
        filters.add(
                new NegateFilter(new NegateFilterOption(
                        new CombinationFilter(new CombinationFilterOption(
                                data,
                                new TypeGroupFilter(new TypeGroupFilterOption(group)),
                                new TimePointFilter(new TimePointFilterOption(LocalTime.MIN, absenceMargin)))))));
        filters.add(
                new AndFilter(new AndFilterOption(
                        new TypeGroupFilter(new TypeGroupFilterOption(VaultEntryTypeGroup.BOLUS)),
                        new ThresholdFilter(new ThresholdFilterOption(value, ThresholdFilter.OVER)))));
    }


# Example 2 
Find all entries with a Bolus value smaller than 60.


    public BolusCGMLess60(List<VaultEntry> data, VaultEntryTypeGroup group, double value) {
        filters.add(
                new CombinationFilter(new CombinationFilterOption(
                        data,
                        new TypeGroupFilter(new TypeGroupFilterOption(group)),
                        new AndFilter(new AndFilterOption(
                                new TypeGroupFilter(new TypeGroupFilterOption(group)),
                                new ThresholdFilter(new ThresholdFilterOption(
                                        value, ThresholdFilter.UNDER)))))));

    }

# Example 3
Find all auto-suspends at night with no bolus events 4h before. 

    public NigthAutoSuspendBolus4h(List<VaultEntry> data, VaultEntryType searchedType, VaultEntryTypeGroup groupInMargin, int timeMarginMinutes, LocalTime startTime, LocalTime endTime) {
        filters.add(new TimeSpanFilter(new TimeSpanFilterOption(startTime, endTime)));
        DatasetMarker pointer = new DatasetMarker();
        filters.add(pointer);
        filters.add(
                new CombinationFilter(new CombinationFilterOption(
                        pointer,
                        new TypeGroupFilter(new TypeGroupFilterOption(groupInMargin)),
                        new TimePointFilter(new TimePointFilterOption(LocalTime.MIN, timeMarginMinutes)))));
        filters.add(new VaultEntryTypeFilter(new VaultEntryTypeFilterOption(searchedType)));
    }
