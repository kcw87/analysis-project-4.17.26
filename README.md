# analysis project 4.17.26

This notebook contains an initial analysis of the Housing Database published by the Department of Buildings, focusing on which neighborhoods saw the greatest number of units added in new building construction since 2010 and in the last ten years. In both cases, the most development happened in Long Island City, followed by many of the gentrifying neighborhoods of West Brooklyn.

The data used is raw data from DOB: https://data.cityofnewyork.us/Housing-Development/Housing-Database/6umk-irkx

The most relevant columns used were the neighborhoods ("NTAName20"), net units added ("ClassANet"), and the permit year ("PermitYear").

The methodology was simple: filter the dataset down to only include new buildings, then group by neighborhood pivoted on the number of net units added by that new construction. Then, I created a second dataset that just included data from the last ten years and performed the same grouping function to group by neighborhoods' units added.

