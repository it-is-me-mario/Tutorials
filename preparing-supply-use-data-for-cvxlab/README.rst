Preparing supply-use data for CVXLab
===================================

Download mario-to-cvxlab_tutorial.zip and extract its working_folder directory.
It contains mario-to-cvxlab_tutorial.ipynb and aggregation.xlsx at its root,
with model_settings.xlsx and its LICENSE in the cvxlab subfolder.
Open the notebook in that working folder. It uses working_folder = os.getcwd();
change this variable to an absolute path when running from another directory.

The notebook follows a CVXLab modelling question through source selection,
download, parsing, national extraction, aggregation, inspection and export.
The worked database is EXIOBASE 3.8.2, Italy, 2022, with 76 activities,
79 products, seven final-demand categories, all source factor values grouped
into Value added and only CO2 - combustion - air selected as CO2 emissions.

The archive supplies the initial inputs in their working-folder layout. The notebook
passes member categories through set_data. Further reporting groups are
configured in CVXLab sets, separately from MARIO economic aggregation. to_cvxlab generates cvxlab/sets.xlsx and
numerical input tables under cvxlab/input_data/.
No input_data workbook or archive of precomputed results is required.
The receiving settings omit optional reporting aggregations; equations,
variables and filters are preserved.

The current CVXLab tutorial uses its own fictitious inputs; the empirical
exports in this example are prepared separately.

The notebook saves source archives in the working folder and figures under
figures/. Original archives are not included in this repository. Follow the
Environment setup in the CVXLab tutorial:
https://cvxlab.readthedocs.io/en/latest/tutorials/input_output_analysis_mario/0_main.html#environment-setup

Source attribution
------------------

Stadler et al. (2021), EXIOBASE 3, version 3.8.2, observation year 2022:
https://doi.org/10.5281/zenodo.5589597
EXIOBASE-derived inputs and figures are CC-BY-SA-4.0. The receiving
configuration retains its separate Apache 2.0 licence in cvxlab/LICENSE.
See cvxlab/README.rst for details.
