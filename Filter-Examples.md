

# Example 1
Find all entries with an CGM Value greater than 180 with no Meal Event three hours before or after. 

`
public class BolusGreater180NoMeal3h extends FilterFactory {
//... einen Bolus bei einem CGM Wert > 180 enthalten und 3h davor oder danach keine Meal-Events sind.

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
`