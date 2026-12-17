# Flu_NPI

## Data Sources

This project uses epidemiological, behavioral, and policy datasets at the U.S. state level and across the nine most populous counties in Texas.

## State-Level Data

•	Mask-wearing: Public mask use was obtained from the Carnegie Mellon Delphi Group / Facebook COVID-19 Trends and Impact Survey ("Other People Masked" indicator) via COVIDcast [1].

•	School-building closure policy: Obtained from the Oxford COVID-19 Government Response Tracker (OxCGRT) school closure index (0: no measures; 1: recommend closing; 2: require closing for some levels or categories; 3: require closing for all levels) [2].

•	Older-adult protection: Obtained from the OxCGRT elderly protection index for long-term care facilities (LTCFs) and the community (0: no measures; 1: recommended isolation, hygiene, and visitor limitations; 2: narrow restrictions for isolation and stricter visitor limitations; 3: extensive restrictions for isolation and hygiene, with all non-essential external visitors prohibited) [2].

•	Mobility index: Defined as the first principal component of four Google COVID-19 Community Mobility Report series (retail/recreation, transit stations, workplaces, and residential) [3].

•	Influenza-associated outpatient activity (ILIp): Defined as the product of influenza-like illness (ILI) percentage and laboratory percent positivity [4].

•	Hospitalizations: Influenza-related hospital admissions were obtained from the U.S. Department of Health & Human Services (HHS) [5].

## Texas County-Level Data

County-level data were obtained for the nine most populous counties in Texas: Bexar, Collin, Dallas, Denton, El Paso, Harris, Hidalgo, Tarrant, and Travis.

•	Hospitalizations: Influenza-related hospital admission data were obtained from the Texas Department of State Health Services (DSHS) Inpatient Research Data File (IPRDF) [6].

•	Mask-wearing: County-level mask-use estimates were obtained from the Facebook/Delphi COVID-19 Trends and Impact Survey via COVIDcast, using the "Other People Masked" indicator [1].

•	General mobility: Overall mobility was measured using SafeGraph data, which aggregates anonymized mobile device location information. For each county, all visits from census block groups (CBGs) to points of interest (POIs) were included, regardless of whether the POI was located in the same or a different CBG. All industry categories were included except elementary and secondary schools [7].

•	School mobility: School-specific mobility was obtained from SafeGraph and restricted to visits to elementary and secondary schools within each county [7].
 
## References

1-	Delphi Group. COVIDcast Dashboard n.d. https://delphi.cmu.edu/covidcast/.

2-	Hale T, Angrist N, Goldszmidt R, Kira B, Petherick A, Phillips T, et al. A global panel database of pandemic policies (Oxford COVID-19 Government Response Tracker). Nat Hum Behav 2021;5:529–38.

3-	Google. COVID-19 Community Mobility Reports n.d.

4-	CDC. Past Weekly Report. FluView n.d. https://www.cdc.gov/fluview/surveillance/past-reports.html 

5-	U.S. Department of Health & Human Services - COVID-19 Reported Patient Impact and Hospital Capacity by State Timeseries (RAW) n.d. https://healthdata.gov/Hospital/COVID-19-Reported-Patient-Impact-and-Hospital-Capa/g62h-syeh

6-	Texas Health Care Information Collection (THCIC) n.d. https://www.dshs.texas.gov/center-health-statistics/texas-health-care-information-collection

7-	SafeGraph | POI Data, Business Listings, & Foot-Traffic Data n.d. https://www.safegraph.com/

