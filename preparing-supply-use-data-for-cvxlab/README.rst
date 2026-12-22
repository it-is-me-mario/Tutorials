Preparing supply-use data for CVXLab: Italy 2022
===============================================

Run preparing_supply_use_data_for_cvxlab.ipynb from this folder.
The notebook downloads or reuses EXIOBASE 3.8.2, parses the 2022 SUT and its
matching industry satellites, extracts Italy with product imports separate
from value added, aggregates, inspects and exports to CVXLab.

aggregation.xlsx is the filled native MARIO workbook: 77 activities,
79 products, seven final-demand categories, one value-added account and one
CO2 account. All 12 source factor components and the five selected CO2 mass
accounts are retained in the grouped sums.

Electricity generation has eight groups: Coal, Gas, Nuclear, Hydro,
Solar and wind, Bioenergy, Other renewables and Other fossil.
Solar and wind combines wind, photovoltaic and solar thermal, with its
reference internal mix fixed. The group coefficient is about 0.376 kg
CO2/EUR. It retains the questionable source allocations, including solar
thermal; grouping does not validate them. Independent Solar and Wind
expansions cannot be represented. Nuclear remains inactive.

The source electricity import share is 8.91% of internal monetary uses;
Italy is a net importer. Monetary shares are not a physical kWh mix.
The 2022 table includes estimated detail; see the EXIOBASE release notes.

per cvxlab/ contains model_settings.xlsx, sets.xlsx and
input_data/input_data.xlsx, plus source and licence notices. These files
are the receiving configuration and generated inputs. The supplied
settings' variables, equations, filters and table keys are preserved.
The tutorial ends at export; model scenarios are specified in CVXLab.

source_data/ is an external cache for the two original ZIPs, not part of
the published tutorial. A prepared workshop copy can link to local archives.
The notebook downloads only missing files and can reuse the cache offline.
Source monetary values are EUR and CO2 values are kg. No source archive is
included in the tutorial package.

Installation
------------

Use the notebook's single-environment installation instructions. They
select the tested MARIO development candidate from PR #198 at commit
faf124b43067be83a0eb25b880a1606dbad71d63 and an unpinned CVXLab requirement.
This compatibility update is not a MARIO 1.3.7 release. Replace the source
install only after a published release has passed the same workflow.

Source attribution
------------------

Stadler et al. (2021), EXIOBASE 3, version 3.8.2, observation year 2022:
https://doi.org/10.5281/zenodo.5589597
EXIOBASE-derived numerical inputs are CC-BY-SA-4.0. The receiving
configuration retains its separate Apache 2.0 licence in per cvxlab/LICENSE.
See per cvxlab/README.rst for details.

Verification
------------

The full notebook was executed on 22 December 2026: 16 code cells, from the
public parser through aggregation and to_cvxlab, using Python 3.14.7,
MARIO 1.3.7.dev0 (PR #198), CVXLab 1.1.0, pandas 2.3.3 and NumPy 2.5.5.
The actual receiving settings and generated workbooks were loaded into a
CVXLab SQLite database. Every baseline input was compared by coordinates
with MARIO and independent source sums; domestic plus imported uses
reconcile for every product and buyer in intermediate use and final demand.
All 12 factor components and the selected CO2 source flows are retained.
Maximum individual-cell differences remain below 0.0001 in source units.
The blank scenario templates load as zero as declared.

The original settings cells and retained set attributes were checked
unchanged. Scenario models were not solved; the notebook ends at export.
Inactive activities include uranium/thorium mining, Nuclear and
Extra-territorial organizations and bodies; the uranium/thorium and
extra-territorial products also have zero output. They remain in the data.
The receiving model must handle them before using inverse output matrices.
