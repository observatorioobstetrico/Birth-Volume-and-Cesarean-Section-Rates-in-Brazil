# Birth Volume and Cesarean Delivery Rates in Brazil: A Nationwide Multilevel Analysis&nbsp;

## Variables (`data/facility_years.csv`)

| Variable | Description |
| :---- | :---- |
| `year` | Year of SINASC data |
| `cnes` | Facility code (CNES) |
| `cod_mun`, `uf` | Municipality (6-digit IBGE code) and state of the facility |
| `live_births`, `cesareans` | Live births and cesarean deliveries recorded in SINASC (field `PARTO` \= 2\) |
| `beds` | Funding source from CNES registered beds: `SUS` \= only SUS beds (public); `Misto` \= SUS and non-SUS beds (mixed); `Privado` \= no SUS beds (private) |
| `high_risk` | High-risk pregnancy accreditation in CNES (habilitação codes 1401, 1402, 1413, 1414): `Yes`/`No` |
| `typology` | IBGE rural–urban typology grouped into `Rural`, `Intermediario` (intermediate) and `Urbano` (urban) |
| `hdi_state` | State Human Development Index of the year |
| `pct_black_brown` | % of live births to mothers recorded as Black or brown (`RACACORMAE` 2 or 4\) |
| `pct_previous_cesarean` | % of live births to mothers with ≥1 previous cesarean (`QTDPARTCES` ≥ 1\) |
| `pct_preterm` | % of live births before 37 weeks of gestation (`GESTACAO`); available for eligible facility-years |
| `eligible` | ≥100 live births in the year (main analysis population) |
| `included_main_model` | Eligible and complete data for all covariates of the main model |
| `in_sensitivity` | Complete data for the reduced sensitivity model, any volume |

&nbsp;