# Outline
With this article we provide you with a few examples that should get you started with creating a complex filter. 

# Example 1
Find all entries with an CGM Value greater than 180 with no Meal Event three hours before or after. 



    List<Filter> filters = new ArrayList<>();

    public BolusGreater180NoMeal3h(List<VaultEntry> data) {
        filters.add(
                new NegateFilter(new NegateFilterOption(
                        new CombinationFilter(new CombinationFilterOption(
                                data,
                                new TypeGroupFilter(new TypeGroupFilterOption(VaultEntryTypeGroup.MEAL)),
                                new DateTimePointFilter(new DateTimePointFilterOption(
                                    Date.from(Instant.MIN), 3*60)))))));
        filters.add(
                new AndFilter(new AndFilterOption(
                        new TypeGroupFilter(new TypeGroupFilterOption(VaultEntryTypeGroup.BOLUS)),
                        new ThresholdFilter(new ThresholdFilterOption(180, ThresholdFilter.OVER)))));
    }
**Used Filters:** [NegateFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/NegateFilter.html), [CombinationFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/CombinationFilter.html), [TypeGroupFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/TypeGroupFilter.html), [AndFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/AndFilter.html), [ThresholdFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/ThresholdFilter.html)

# Example 2 
Find all entries with a Bolus value smaller than 60.

    List<Filter> filters = new ArrayList<>();

    public BolusCGMLess60(List<VaultEntry> data) {
        filters.add(
                new AndFilter(new AndFilterOption(
                        new TypeGroupFilter(new TypeGroupFilterOption(VaultEntryTypeGroup.BOLUS)),
                        new ThresholdFilter(new ThresholdFilterOption(
                                60, ThresholdFilter.UNDER)))));

    }
**Used Filters:** [TypeGroupFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/TypeGroupFilter.html), [AndFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/AndFilter.html), [ThresholdFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/ThresholdFilter.html)

# Example 3
Find all auto-suspends at night with no bolus events 4h before.  

    List<Filter> filters = new ArrayList<>();
    LocalTime nightStart = LocalTime.of(21, 0);
    LocalTime nightEnd = LocalTime.of(6, 0);

    public NigthAutoSuspendBolus4h_concr(List<VaultEntry> data) {
        filters.add(
                new CombinationFilter(new CombinationFilterOption(
                        data,
                        new TypeGroupFilter(new TypeGroupFilterOption(VaultEntryTypeGroup.BOLUS)),
                        new DateTimePointFilter(new DateTimePointFilterOption(
                                Date.from(Instant.MIN), 0, 4 * 60)))));
        filters.add(new TimeSpanFilter(new TimeSpanFilterOption(nightStart, nightEnd)));
        filters.add(new VaultEntryTypeFilter(new VaultEntryTypeFilterOption(VaultEntryType.PUMP_AUTONOMOUS_SUSPEND)));
    }
**Used Filters:** [CombinationFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/CombinationFilter.html), [TypeGroupFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/TypeGroupFilter.html), [DateTimePointFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/DateTimePointFilter.html), [TimeSpanFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/TimeSpanFilter.html), [VaultEntryTypeFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/VaultEntryTypeFilter.html)

# Example 4
Find all entries with cgm value less than 70 and a Glucose elevation of more than 20 within 5 hours.



    List<Filter> filters = new ArrayList<>();

    public GlucoseElevation(List<VaultEntry> data) {
        filters.add(
                new CombinationFilter(new CombinationFilterOption(
                        data,
                        new AndFilter(new AndFilterOption(
                                new VaultEntryTypeFilter(new VaultEntryTypeFilterOption(
                                        VaultEntryType.GLUCOSE_ELEVATION_30)),
                                new ThresholdFilter(new ThresholdFilterOption(
                                        20,
                                        ThresholdFilter.OVER)))),
                        new DateTimePointFilter(new DateTimePointFilterOption(
                                Date.from(Instant.MIN), 5 * 60, 0)))));
        filters.add(
                new CombinationFilter(new CombinationFilterOption(
                        data,
                        new VaultEntryTypeFilter(new VaultEntryTypeFilterOption(
                                VaultEntryType.GLUCOSE_CGM)),
                        new ThresholdFilter(new ThresholdFilterOption(
                                70,
                                ThresholdFilter.UNDER)))));

    }
**Used Filters:** [CombinationFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/CombinationFilter.html), [AndFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/AndFilter.html), [DateTimePointFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/DateTimePointFilter.html), [ThresholdFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/ThresholdFilter.html), [VaultEntryTypeFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/VaultEntryTypeFilter.html)

# Example 5
Find all exercise entries after the second MEAL event after sleep.

    List<Filter> filters = new ArrayList<>();

    public TypeAfterNthEventAfterEvent(List<VaultEntry> data) {
        List<Filter> innerFilters = new ArrayList<>();

        innerFilters.add(
                new PositionFilter(new PositionFilterOption(
                        new TypeGroupFilter(new TypeGroupFilterOption(
                                VaultEntryTypeGroup.SLEEP)),
                        PositionFilter.LAST)));
        innerFilters.add(
                new CounterFilter(new CounterFilterOption(
                        new TypeGroupFilter(new TypeGroupFilterOption(
                                VaultEntryTypeGroup.MEAL)),
                        2, false)));
        innerFilters.add(new TypeGroupFilter(new TypeGroupFilterOption(
                VaultEntryTypeGroup.EXERCISE)));
        filters.add(new LogicFilter(new LogicFilterOption(innerFilters, true)));

    }
**Used Filters:** [PositionFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/PositionFilter.html), [CounterFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/CounterFilter.html), [TypeGroupFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/TypeGroupFilter.html), [LogicFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/LogicFilter.html)

# Example 6
Exclude all days without exercise entries.

    List<Filter> filters = new ArrayList<>();

    public NoDateTimeSpansWithoutGroup(List<VaultEntry> data) {
        List<Filter> innerfilters = new ArrayList<>();

        innerfilters.add(new QueryFilter(new QueryFilterOption(
                new TypeGroupFilter(new TypeGroupFilterOption(VaultEntryTypeGroup.EXERCISE)),
                1,
                QueryFilterOption.DONT_CARE)));
        filters.add(
                new TimeClusterFilter(new TimeClusterFilterOption(
                        innerfilters,
                        null,
                        24 * 60,
                        0)));
    }
**Used Filters:** [QueryFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/QueryFilter.html), [TypeGroupFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/TypeGroupFilter.html), [TimeClusterFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/TimeClusterFilter.html)

# Example 7
Exclude all afternoons with a high STRESS level, a CGM > 200 and with more than 2 BOLUS entries.

    List<Filter> filters = new ArrayList<>();
    LocalTime startTime = LocalTime.of(14, 0);
    long lengthOfAfternoon = TimeClusterFilter.HOUR * 4;
    double highStress = 100.0;

    public ExcludeTimespanWithCriteria() {

        List<Filter> innerFilters = new ArrayList<>();
        innerFilters.add(
                new QueryFilter(new QueryFilterOption(
                        new AndFilter(new AndFilterOption(
                                new VaultEntryTypeFilter(new VaultEntryTypeFilterOption(VaultEntryType.STRESS)),
                                new ThresholdFilter(new ThresholdFilterOption(highStress, ThresholdFilter.OVER)))),
                        1, QueryFilter.DONT_CARE))
        );
        innerFilters.add(
                new QueryFilter(new QueryFilterOption(
                        new AndFilter(new AndFilterOption(
                                new VaultEntryTypeFilter(new VaultEntryTypeFilterOption(VaultEntryType.GLUCOSE_CGM)),
                                new ThresholdFilter(new ThresholdFilterOption(200, ThresholdFilter.OVER)))),
                        1, QueryFilter.DONT_CARE))
        );
        innerFilters.add(
                new QueryFilter(new QueryFilterOption(
                        new TypeGroupFilter(new TypeGroupFilterOption(VaultEntryTypeGroup.BOLUS)),
                        QueryFilter.DONT_CARE, 2))
        );
        filters.add(
                new NegateFilter(new NegateFilterOption(
                        new TimeClusterFilter(new TimeClusterFilterOption(
                                innerFilters, startTime, lengthOfAfternoon, TimeClusterFilter.DAY - lengthOfAfternoon)))));

    }

**Used Filters:** [QueryFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/QueryFilter.html), [AndFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/AndFilter.html), [VaultEntryTypeFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/VaultEntryTypeFilter.html), [ThresholdFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/ThresholdFilter.html), [TypeGroupFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/TypeGroupFilter.html), [NegateFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/NegateFilter.html), [TimeClusterFilter](https://tiwegh.github.io/OpenDiabetes/de/opendiabetes/vault/processing/filter/TimeClusterFilter.html)