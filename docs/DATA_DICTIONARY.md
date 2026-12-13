# Data Dictionary

The SQL script documents the following fields in the cleaned flight dataset. Names below follow the supplied SQL comments.

| Field | Meaning |
|---|---|
| `year` | Year of the data |
| `month` | Month of the data |
| `carrier` | Carrier code |
| `carrier_name` | Carrier name |
| `airport` | Airport code |
| `airport_name` | Airport name |
| `arr_flights` | Number of arriving flights |
| `arr_del15` | Number of flights delayed by 15 minutes or more |
| `carrier_ct` | Carrier-attributed delay count |
| `weather_ct` | Weather-attributed delay count |
| `nas_ct` | National Airspace System (NAS)-attributed delay count |
| `security_ct` | Security-attributed delay count |
| `late_aircraft_ct` | Late-aircraft-attributed delay count |
| `arr_cancelled` | Number of cancelled flights |
| `arr_diverted` | Number of diverted flights |
| `arr_delay` | Total arrival delay |
| `carrier_delay` | Delay attributed to the carrier |
| `weather_delay` | Delay attributed to weather |
| `nas_delay` | Delay attributed to the NAS |
| `security_delay` | Delay attributed to security |
| `late_aircraft_delay` | Delay attributed to late aircraft arrival |

## Notes
- The SQL comments describe the measures but do not specify the unit for every delay field. Confirm the source dataset's official documentation before interpreting delay values as minutes or another unit.
- The source CSV filename referenced in the notebook is `Airline_Delay_Cause.csv`.
- The SQL script queries a table named `Cleaned_flights$` in a database named `Airline Delay`.
