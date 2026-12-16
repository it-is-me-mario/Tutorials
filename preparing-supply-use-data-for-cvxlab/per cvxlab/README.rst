EXIOBASE 2019 supply-use data for CVXLab
========================================

Run preparing_supply_use_data_for_cvxlab.ipynb from the parent folder.
It downloads the public EXIOBASE 3.8.2 SUT and its matching 2019 ixi IOT,
extracts Italy with product imports separate from value added, aggregates
and inspects the database, and exports its baseline through to_cvxlab.

The prepared database has 18 products, 19 activities and 7 final-demand
categories. All 12 source factor components are summed into Value added.
The sole satellite is CO2 emissions, the sum of the five source accounts
listed in the notebook and native aggregation workbook. The separate
biogenic-waste CO2 row is excluded. No GHG characterisation is applied.

All 12 electricity products become Electricity. Generation activities form
Low-carbon power generation (nuclear, hydro, wind, solar PV, solar thermal,
marine and geothermal) and Combustion and other power generation (coal,
gas, petroleum, biomass and waste, and electricity nec). Nuclear has zero
production in the source. Steam/heat and transmission/distribution remain
separate. Secondary electricity supply from other industries is retained.

The workbook aggregates the other sectors too. The generation grouping
retains all source emissions and their allocations, including the anomalous
solar-thermal account. A group coefficient is sum of emissions / sum of
output. It represents the reference composition of the group and cannot
describe independent expansion of a member technology.

Units
-----

Monetary values are EUR, as declared by the SUT payload. CO2 is kg.
Data are not rescaled. The matching IOT's monetary core uses million EUR,
but its absolute satellite flows are attached without importing monetary
coefficients. Electricity supply shares in the SUT are value shares;
physical generation targets require an explicit valuation assumption.

Files and receiving domains
---------------------------

* model_settings.xlsx: full receiving settings, including both symbolic
  problems. Equations, variables, filters and table keys are preserved.
* sets.xlsx: the single classified receiver workbook. It contains 18
  products, 26 accounts (19 intermediate, 7 final), two extensions (Value
  added and CO2 emissions), and the region and scenario definitions.
* input_data/input_data.xlsx: six populated baseline tables and three
  unmapped scenario templates.

The six baseline tables are make_0, use_0, imports_0, extensions_0,
total_activity_0 and total_demand_0. extensions_0 has 45 records: 19
value-added records and 26 CO2 records. The settings declare no VY input.
VY and IMP_c are zero in this source case and are not mapped.

The delta_make, delta_use and delta_imports templates cover reference,
domestic_power, power_mix and mixed_case. Their values remain blank:
MARIO does not derive policy shocks. CVXLab applies blank_fill=0 during
loading. The baseline tables themselves have no scenario dimension.

The export synchronises products, accounts and extensions with MARIO while
preserving attributes of retained members and the other domains. If the
aggregation changes, update the associated categories/reporting groups.
The preparation notebook ends at export. Scenario definition and model
solution belong to the receiving CVXLab workflow.

The supplied settings' source SHA-256 is a1a58979ce162e9ea17a8c0e0e3c546f1980820d93dba95362615fbe6ec48d41.
The export can rewrite XLSX packaging metadata; its settings cells are
checked against the supplied workbook.

Source attribution and reuse
----------------------------

Stadler et al. (2021), EXIOBASE 3, version 3.8.2, observation year 2019:
https://doi.org/10.5281/zenodo.5589597
Source notes:
https://zenodo.org/records/5589597/files/readme.txt?download=1

EXIOBASE-derived numerical inputs are distributed under CC-BY-SA-4.0.
This example extracts Italy, separates imports, aggregates classifications
and sums the selected CO2 and value-added accounts. Original source flows
and absolute emissions are retained in these sums. These transformations
are teaching/model-preparation choices, not official source revisions.

The receiving model configuration is derived from CVXLab's input-output
analysis tutorial and retains its separate Apache 2.0 LICENSE:
https://github.com/cvxlab/cvxlab/tree/466b50c2c5ad8b4b2a7f02f71da5f473decbc81d/docs/source/tutorials/input_output_analysis_mario

Retain the data acknowledgement and the configuration's licence when
sharing the materials. The large source archives are downloaded separately.
