# Morocco Regional Water Stress & Climate Dataset (2014-2024)

Clean, multi-source hydro-climatic dataset covering **4 Moroccan river basins** (**Loukkos**, **Bouregreg**, **Souss-Massa**, and **Draa**) from **January 2014 to December 2024** (528 basin-month observations, zero missing values).

## Folder Structure

### data_processed/
- maroc4_climate_2014_2024.csv: Monthly climate panel for the 4 basins (528 rows, 2014-2024)
- 	rain_maroc4.csv: Chronological training split (2014-2021, 384 rows)
- 	est_maroc4.csv: Chronological test split (2022-2024, 144 rows)
- maroc_10_basins.csv: Aridity summary across 10 Moroccan river basins
- arrages_2014_2024.csv: National dam fill rate (2014-2024)
- souss_validation_2014_2024.csv: Annual rainfall & river-flow validation for Souss-Massa (ABHSM vs ERA5, 2014-2024)
- griculture_2014_2022.csv: National annual crop production (MAPMDREF, 2014-2022)

### data_raw/
- open_meteo/: Daily Open-Meteo ERA5 weather series for 6 Souss-Massa locations
- 
asa_power/: Daily NASA POWER relative humidity (RH2M) for 6 Souss-Massa locations
- miyah/: Miyah.ma monthly climate tables (Loukkos, Bouregreg, Draa), 10-basin summary, and national reservoirs
- bhsm_and_agri/: ABHSM Souss-Massa annual discharge/rainfall, ERA5 annual rainfall, and MAPMDREF crop tables

## Sources
- **Miyah.ma**: https://www.miyah.ma
- **Open-Meteo (ERA5)**: https://open-meteo.com
- **NASA POWER**: https://power.larc.nasa.gov
- **ABH Souss-Massa (ABHSM)**: Official river-flow and station rainfall records
- **MAPMDREF**: National annual crop production statistics
