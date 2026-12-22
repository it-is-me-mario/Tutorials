Preparing supply-use data for CVXLab
===================================

Start from a CVXLab modelling problem and use MARIO to identify a suitable
source, prepare and explore the database, and export the required inputs.
Run preparing_supply_use_data_for_cvxlab.ipynb from this folder, following
its single-environment installation instructions for MARIO 1.3.7 or later.
CVXLab is installed without a version pin.

The worked dataset is EXIOBASE 3.8.2, Italy, 2022. The notebook explains the
selection criteria and links to MARIO Database Explorer. It parses the SUT
with matching industry satellite flows, extracts the national economy with
product imports separate from value added, aggregates and exports to CVXLab.

aggregation.xlsx is the filled native MARIO workbook: 76 activities,
79 products, seven final-demand categories, one value-added account and one
combustion-CO2 account. All 12 source factor components are retained in
Value added. Only CO2 - combustion - air is selected as CO2 emissions.
Separate agricultural, waste, cement and lime accounts are excluded.

The seven electricity-generation groups are Coal, Gas, Nuclear, Hydro,
Solar and wind, Bioenergy and other renewables, and Other fossil.
The reference composition of a grouped activity remains fixed. Monetary
supply shares are distinct from physical generation shares.

per cvxlab/ contains model_settings.xlsx, sets.xlsx and
input_data/input_data.xlsx, plus source and licence notices. The supplied
settings' variables, equations, filters and table keys are preserved.
The tutorial ends at export; model scenarios are specified in CVXLab.

source_data/ is an external cache for the two original ZIPs, not part of
the published tutorial. A prepared workshop copy can link to local archives.
The notebook downloads only missing files and can reuse the cache offline.
Source monetary values are EUR and CO2 values are kg. No source archive is
included in the tutorial package.

Source attribution
------------------

Stadler et al. (2021), EXIOBASE 3, version 3.8.2, observation year 2022:
https://doi.org/10.5281/zenodo.5589597
EXIOBASE-derived numerical inputs are CC-BY-SA-4.0. The receiving
configuration retains its separate Apache 2.0 licence in per cvxlab/LICENSE.
See per cvxlab/README.rst for details.

Verification
------------

The full notebook was executed on 22 December 2026: 19 code cells, from
parsing through aggregation and to_cvxlab. All six baseline tables were
compared by coordinates and loaded into CVXLab SQLite with the supplied
settings and sets. Domestic plus imported intermediate and final uses
reconcile for every product and purchaser with independently aggregated
source blocks. All factor values and the selected combustion emissions
are retained. The blank delta templates load as zero as declared.
Settings cells and retained set attributes were checked unchanged.
Scenario models were not solved; the notebook ends at export.
