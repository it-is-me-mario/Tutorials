Preparing supply-use data for CVXLab
====================================

Current example: Italy, EXIOBASE 3.8.2, reference year 2019.

Run preparing_supply_use_data_for_cvxlab.ipynb from this folder. It downloads
the public source files, parses the SUT with matching satellite flows,
extracts Italy with separate imports, aggregates the whole economy,
inspects the database and exports to per cvxlab/ with to_cvxlab.

aggregation.xlsx is the native MARIO mapping. per cvxlab/ contains the
receiving settings, classified sets and input data. Monetary values are
EUR and the sole satellite is CO2 emissions in kg. The result has 18
products, 19 activities, 7 final-demand categories and all value added.

The generation groups are Low-carbon power generation and Combustion and
other power generation. The grouping preserves the source's absolute
emissions, including documented small-technology anomalies. It does not
validate individual technology factors or convert value shares to kWh.

See overview.rst for the web explanation and per cvxlab/README.rst for
input tables, units, source attribution and the distinct data/model licences.

The emissions/ and emissions-and-energy/ folders and matching archives
retain the earlier ISTAT 2022 variants. They are separate historical
examples and are not inputs to this EXIOBASE workflow.
