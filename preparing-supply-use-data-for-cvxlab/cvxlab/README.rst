CVXLab receiving configuration
==============================

Save model_settings.xlsx and sets.xlsx in the cvxlab subfolder of your
working folder. model_settings.xlsx defines sets, tables, variables, filters
and equations. sets.xlsx provides classified member domains, reporting
groups, regions and scenario labels. These attributes are model configuration;
MARIO cannot infer them from matrix names alone.

The notebook's to_cvxlab call updates the mapped set members and generates
input_data/input_data.xlsx from the MARIO database. Six baseline tables are
filled: make_0, use_0, imports_0, extensions_0, total_activity_0 and
total_demand_0. The unmapped delta templates stay blank and use blank_fill=0
when loaded by CVXLab. The notebook does not solve numerical scenarios.

The supplied sets contain 79 products, 83 accounts (76 activities and seven
final-demand categories), Value added and CO2 emissions, two region labels
and four scenario labels. The emissions indicator is combustion CO2 in kg;
economic values are EUR. All original factor values are retained in Value added.

Source attribution
------------------

The model configuration is derived from CVXLab's input-output analysis tutorial:
https://github.com/cvxlab/cvxlab/tree/466b50c2c5ad8b4b2a7f02f71da5f473decbc81d/docs/source/tutorials/input_output_analysis_mario
It retains the separate Apache 2.0 LICENSE alongside these files.

Classified member names derive from EXIOBASE 3.8.2 (2022), extracted for Italy
and aggregated for this example, under CC-BY-SA-4.0:
https://doi.org/10.5281/zenodo.5589597
