# Power BI Dashboard Guide

## Dashboard file
`Airline Delay Dashboard.pbix`

The supplied PBIX report layout contains report sections with these names:
1. Navigation page
2. KPI's
3. Performance and Delay Cause
4. Key Contributors
5. Time Series Analysis

This guide describes the report sections based on the embedded report metadata. The actual visual values, slicer behaviour, relationships and measure definitions should be checked in Power BI Desktop before publishing screenshots or making claims about specific results.

## Suggested navigation
- Start at **Navigation page** to orient the viewer.
- Use **KPI's** for the overall flight and delay indicators.
- Use **Performance and Delay Cause** to explore delay performance and causes.
- Use **Key Contributors** to examine the carriers or airports contributing to delays.
- Use **Time Series Analysis** to inspect changes over time.

## Recommended README screenshots
Export genuine screenshots from Power BI Desktop and place them in a `screenshots/` folder:
- `dashboard_overview.png` — Navigation page
- `kpi_overview.png` — KPI's page
- `performance_delay_causes.png` — Performance and Delay Cause page
- `key_contributors.png` — Key Contributors page
- `time_series_analysis.png` — Time Series Analysis page

Do not use mockups as if they were actual dashboard screenshots.

## Publishing considerations
- Check that the dataset and any source files may be redistributed before uploading them.
- A PBIX can contain imported data. Review it for sensitive or restricted information before making the repository public.
- If sharing the PBIX is not appropriate, publish screenshots and instructions instead, and explain how an authorised user can connect the source data.
