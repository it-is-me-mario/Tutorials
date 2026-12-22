Prepare Italy's 2022 supply-use database for an economy-wide model of changes
in electricity supply. The modelling question determines the source database,
its accounting representation and its aggregation. This tutorial ends with
classified sets and input tables for CVXLab.

.. _problem-statement:

.. admonition:: Problem statement

   Compare the baseline economy with alternatives that replace electricity
   imports with domestic supply, change the domestic generation mix, or combine
   these changes. The quantities of interest are domestic value added, product
   imports and direct CO2 emissions. All cases share one observation year.

   The data must distinguish products from producing activities, electricity
   from other products, and domestic purchases from imports. A common electricity
   product must retain multiple producers with compatible CO2 accounts.

   The `CVXLab tutorial <https://cvxlab.readthedocs.io/en/dev/tutorials/input_output_analysis_mario/0_main.html>`_
   develops the receiving model and scenarios. Here, prepare the required
   database and export its inputs.

.. _environment-and-inputs:
.. _run-the-tutorial:
.. _tutorial-materials:
.. _additional-satellite-variants:

.. rubric:: Tutorial materials

* :download:`Notebook <preparing_supply_use_data_for_cvxlab.ipynb>`: the complete
  download-to-export workflow.
* :download:`aggregation.xlsx <aggregation.xlsx>`: the filled native MARIO
  workbook defining all classification groups.
* :download:`cvxlab_model.zip <cvxlab_model.zip>`: receiving model settings,
  classified sets, input tables and source notices.

Extract the archive beside the notebook to obtain ``per cvxlab/``. Keep
``aggregation.xlsx`` in that working folder and run the notebook there.
The readable companion is available as :doc:`Notebook <notebook>`.

.. rubric:: Installation

Use one environment for MARIO and CVXLab. The commands select the tested
MARIO development candidate in `PR #198 <https://github.com/it-is-me-mario/MARIO/pull/198>`_,
which supports Python 3.14 and ``cvxlab>=1.1`` without an upper version bound.
MARIO 1.3.6 has incompatible dependency pins for CVXLab 1.1.

.. code-block:: bash

   conda create -n mario_cvxlab_tutorial python=3.14 pip
   conda activate mario_cvxlab_tutorial
   python -m pip install "mariopy @ git+https://github.com/it-is-me-mario/MARIO.git@faf124b43067be83a0eb25b880a1606dbad71d63" cvxlab jupyterlab
   python -m pip check
   python -m jupyter lab

Select this environment as the notebook kernel. Replace the source-install
command when a published MARIO release includes and verifies this compatibility
update.

Database selection
------------------

Start from the requirements of the model:

* A monetary SUT retaining distinct products and producing activities.
* Domestic uses and product-level imports, including final demand.
* Explicit generation activities supplying a common electricity product.
* Direct CO2 accounts aligned with the producing activities.
* Public source files for a reproducible year and release.

.. list-table:: Matching the data to the problem
   :header-rows: 1
   :widths: 20 45 35

   * - Candidate
     - Relevant characteristics
     - Consequence
   * - ISTAT national SUT
     - Domestic/imported uses and compatible satellites. Electricity, gas,
       steam and air conditioning share one activity at the available resolution.
     - Further disaggregation is needed to vary generation technologies.
   * - EXIOBASE monetary SUT
     - Distinct products and activities, 12 generation activities and matching
       industry-level satellites.
     - Supports national extraction and technology groups supplying one
       electricity product.

Choose `EXIOBASE 3.8.2 <https://doi.org/10.5281/zenodo.5589597>`_, **Italy, 2022**.
The public SUT is the economic core; its matching industry-by-industry IOT
supplies absolute satellite flows aligned to the activity and final-demand axes.
The economic database remains a SUT.

Italy is a large economy and a net importer of electricity. In the source SUT,
imported electricity is **8.91% of internal monetary uses**; the net import share
is **8.36%**. The notebook separates intermediate and final purchases and excludes
exports from this denominator. Eurostat's energy balance reports approximately
15.05% gross and 13.65% net imports relative to internal demand for the same year.
The monetary and physical shares have different valuations and boundaries.
See `Eurostat nrg_cb_e <https://ec.europa.eu/eurostat/databrowser/view/nrg_cb_e/default/table?lang=en>`_
(E7000, GWH, Italy, 2022); a monetary SUT is not a kWh balance.

Use a combined **Solar and wind** activity, keeping other generation groups
distinct. Its direct coefficient is about **0.376 kg CO2/EUR**, against **0.524**
for gas. This remains high for the group. Aggregation retains the questionable
source allocations, including solar thermal, and fixes the internal composition.
The example supports changes to the combined group; it cannot identify separate
photovoltaic and wind expansions.

The `release notes <https://zenodo.org/records/5589597/files/readme.txt?download=1>`_
identify detailed energy data through 2015 and aggregate CO2 updates through
2019. The 2022 table contains estimated detail. These limits remain relevant
to the interpretation of any subsequent scenario.

.. _prepare-the-reference-system:

Database download
-----------------

Obtain the 2022 monetary SUT and its matching ``ixi`` IOT, approximately 0.98 GB
in total. MARIO parses the ZIP files directly. The notebook downloads only
missing files; the download methods verify the published checksums. Existing
archives are used as supplied, allowing a prepared workshop folder to run offline.
Use files from the stated release and year.

.. code-block:: python

   import os
   import mario

   if not os.path.isfile("source_data/MRSUT_2022.zip"):
       mario.download_exiobase3(
           path="source_data", years=2022, table="SUT", version="3.8.2", extract=False,
       )
   if not os.path.isfile("source_data/IOT_2022_ixi.zip"):
       mario.download_exiobase3(
           path="source_data", years=2022, table="IOT", system="ixi",
           version="3.8.2", extract=False,
       )

The source archives are separate from the downloadable tutorial materials.

Database parsing
----------------

Read the SUT and attach satellite flows from the matching IOT. The global
source has 163 activities and 200 products in each of 49 regions.
``calc_all=False`` keeps this step focused on loading the source blocks.

.. code-block:: python

   db = mario.parse_exiobase_sut(
       path="source_data/MRSUT_2022.zip",
       add_extensions="source_data/IOT_2022_ixi.zip",
       year=2022,
       version="3.8.2",
       calc_all=False,
   )

``db`` is a ``mario.Database`` object containing matrices, classifications,
units, metadata and scenarios. This example uses its ``baseline`` scenario.
See `Objects in MARIO <https://www.marioproject.com/en/latest/get_started/table_formats.html#objects-in-mario>`_
and the `parser API <https://www.marioproject.com/en/latest/api_document/mario.parse_exiobase_sut.html>`_.

.. _transformation-to-single-region:

Transformation to single region
-------------------------------

Extract Italy and retain foreign purchases by product, summing over origins:

.. code-block:: python

   db.to_single_region(
       "IT",
       trade_resolution="aggregate",
       imports_by="commodity",
       import_representation="separate",
   )

``U`` and ``Yc`` contain domestic intermediate uses and final demand.
``IMP_a`` and ``IMP_Y`` contain their imported counterparts, separately from
value added. Exports remain in final demand for domestic production.
Foreign production impacts are outside this national representation.

Keep the five non-overlapping CO2 mass accounts used here. Their sum excludes
the separate biogenic-waste CO2 row. All factors of production are retained:

.. code-block:: python

   db.keep_extensions([
       "CO2 - combustion - air",
       "CO2 - non combustion - Cement production - air",
       "CO2 - non combustion - Lime production - air",
       "CO2 - agriculture - peat decay - air",
       "CO2 - waste - fossil - air",
   ])

This is CO2 in kg, rather than a characterised GHG total or a life-cycle factor.

.. _translate-the-classifications:
.. _reference-system:

Aggregation
-----------

Aggregate the whole economy to **77 activities and 79 products**, with seven
final-demand categories, one value-added account and one CO2 account.
Manufacturing, mining, agriculture and services remain visible at moderate
resolution. The workbook records every source-to-destination assignment.

All 12 electricity products become ``Electricity``. The original generation
activities form eight groups:

.. list-table:: Electricity-generation activities
   :header-rows: 1
   :widths: 30 70

   * - Activity
     - Native technologies
   * - Coal
     - Coal
   * - Gas
     - Gas
   * - Nuclear
     - Nuclear
   * - Hydro
     - Hydro
   * - Solar and wind
     - Wind, photovoltaic and solar thermal
   * - Bioenergy
     - Biomass and waste
   * - Other renewables
     - Geothermal and tide/wave/ocean
   * - Other fossil
     - Petroleum/other oil derivatives and electricity NEC

Steam/heat, gas supply and electricity transmission/distribution remain
separate. Secondary electricity supply from other industries is retained.
Nuclear has zero production in Italy's source and is not activated here.

All 12 source factor components are summed into ``Value added``. The five
selected CO2 rows become ``CO2 emissions``. The three export categories become
``Exports``. All values in these source accounts are retained; imports follow
the same commodity groups as domestic uses.

``aggregation.xlsx`` is already filled in. To define another classification,
generate a separate native template **before aggregating**:

.. code-block:: python

   db.get_aggregation_excel(
       path="my_aggregation.xlsx",
       levels=["Activity", "Commodity", "Consumption category",
               "Factor of production", "Satellite account"],
   )

Fill each ``Aggregation`` column and use that file in ``aggregate()``.
Repeated labels combine items; one-to-one labels rename them. Update the
receiving set attributes if the target labels change. See the
`aggregation-template API <https://www.marioproject.com/en/latest/api_document/mario.Database.get_aggregation_excel.html>`_.

.. code-block:: python

   db.aggregate(
       io="aggregation.xlsx",
       levels=["Activity", "Commodity", "Consumption category",
               "Factor of production", "Satellite account"],
       calc_all=False,
       zero_output_epsilon=None,
   )

The grouping preserves absolute source emissions and fixes each group's
reference composition. No replacement intensity or artificial output is added.

.. mario-details:: What aggregation changes in a CO2 coefficient

   A group coefficient is:

   .. math::

      e_g = \frac{\sum_{a\in g} E_a}{\sum_{a\in g} X_a}.

   This is a production-weighted average, not the arithmetic mean of the
   source coefficients. A tiny monetary denominator can produce a large ratio.
   In this source, solar thermal has about EUR 18.48 of output and 197.44 million
   kg CO2. PV has about EUR 25.23 million of output and 37.89 million kg CO2;
   Wind has EUR 610.51 million of output and 3.75 million kg CO2.

   The combined group retains all these emissions: about 239.09 million kg
   divided by EUR 635.74 million gives 0.376 kg CO2/EUR. The lower coefficient
   does not validate the solar-thermal allocation. A scenario on the group uses
   its fixed reference recipe, including that allocation, and cannot distinguish
   independent PV and Wind expansions.

.. _explore-the-reference:

Explore the database
--------------------

Use ``get_index()`` for classifications and ``query()`` for matrices as pandas
objects. For example, ``db.get_index("Activity")`` lists the 77 activities;
``db.get_index("Consumption category")`` lists the seven final-demand groups.

Monetary values are **EUR**, as declared by the SUT payload. CO2 is **kg**.
The IOT monetary core uses million EUR, but this workflow attaches only its
absolute satellite flows and does not transfer its monetary coefficients.
Inspect ``db.units`` before comparing quantities.

Supply by activity and product
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

``S`` has 77 activity rows and 79 product columns; ``U`` has the reverse axes.
The combined ``Z`` is 156 by 156 and ``X`` has 156 rows. Both productive
classifications remain present, so the database is still a SUT.

.. figure:: supply_2022.png
   :alt: Italy 2022 aggregated supply matrix, with activities on rows and products on columns.

   Supply in billion EUR on a logarithmic colour scale. Zero cells are blank.
   :download:`Download figure <supply_2022.png>`.

Retrieve the products supplied by Construction:

.. code-block:: python

   db.query("S").xs("Construction", level="Item")

Use ``db.query("U").xs("Construction", level="Item", axis=1)`` to inspect
its domestic purchases instead.

Domestic inputs, imports and value added
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

For each activity, domestic inputs, imports and value added reconcile with
output up to the source's accounting residuals:

.. code-block:: python

   import pandas as pd

   activity_inputs = pd.DataFrame({
       "Domestic intermediate inputs": db.query("U").sum(axis=0),
       "Imported intermediate inputs": db.query("IMP_a").sum(axis=0),
       "Value added": db.query("Va").sum(axis=0),
   })
   activity_inputs.index = activity_inputs.index.get_level_values("Item")
   activity_inputs

``IMP_Y`` contains final-demand imports and is outside this activity cost breakdown.

.. figure:: activity_inputs_2022.png
   :alt: Domestic intermediate purchases, imports and value added of the largest activities.

   The 20 largest activities by the sum of input costs, in billion EUR.
   All original value-added components are retained in the grouped account.
   :download:`Download figure <activity_inputs_2022.png>`.

Electricity supply and imports
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Calculate each producer's share of domestic electricity supply:

.. code-block:: python

   electricity = db.query("S").xs("Electricity", level="Item", axis=1).sum(axis=1)
   electricity.index = electricity.index.get_level_values("Item")
   electricity_shares = electricity / electricity.sum() * 100
   electricity_shares[electricity_shares != 0].sort_values(ascending=False)

The denominator includes secondary electricity supply by other activities.
These are monetary shares. Physical generation targets in kWh require an
explicit valuation assumption in the receiving analysis.

.. figure:: electricity_supply_2022.png
   :alt: Domestic electricity suppliers in Italy 2022, measured in monetary terms.

   Monetary shares of domestic supply. The figure combines secondary suppliers
   under Other activities; their individual rows remain in the database.
   :download:`Download figure <electricity_supply_2022.png>`.

Inspect direct electricity imports by final-demand category:

.. code-block:: python

   db.query("IMP_Y").loc["Electricity"]

For intermediate users, use ``db.query("IMP_a").loc["Electricity"]``.
The notebook combines these blocks into a domestic/imported purchases table,
excluding ``Exports`` from internal final demand. Total electricity imports
are approximately **EUR 4.35 billion**, or **8.91%** of internal monetary uses.

.. figure:: electricity_imports_2022.png
   :alt: Domestic and imported electricity purchases by intermediate users and final demand.

   Purchases in million EUR. Imported final demand remains separate from
   imported intermediate inputs throughout preparation and export.
   :download:`Download figure <electricity_imports_2022.png>`.

CO2 accounts and coefficients
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

``Ea`` contains activity emissions and ``EY`` direct final-demand emissions,
both in kg CO2. Inspect them separately:

.. code-block:: python

   db.units["Satellite account"]
   db.query("Ea").loc["CO2 emissions"].sort_values(ascending=False)
   db.query("EY").loc["CO2 emissions"]

The activity columns of ``e`` contain direct monetary coefficients:

.. code-block:: python

   db.query("e").xs("Activity", level="Level", axis=1)

These are kg CO2/EUR, distinct from life-cycle factors or total upstream
footprints. The notebook lists output, absolute CO2 and the coefficient of
each generation activity. Zero-output accounts remain undefined in that ratio.

.. _impact-continue-in-cvxlab:

Export to CVXLab
----------------

``per cvxlab/model_settings.xlsx`` defines the receiving sets, variables,
tables and equations. ``sets.xlsx`` supplies their classified members and
reporting groups. Export the MARIO database's ``baseline`` values as follows:

.. list-table:: MARIO matrices and CVXLab inputs
   :header-rows: 1
   :widths: 24 30 46

   * - MARIO matrix
     - CVXLab variable
     - CVXLab database table
   * - ``S``
     - ``S_0``
     - ``make_0``
   * - ``U``
     - ``U_0``
     - ``use_0``
   * - ``Yc``
     - ``Y_0``
     - ``use_0``
   * - ``IMP_a``
     - ``IMP_a_0``
     - ``imports_0``
   * - ``IMP_Y``
     - ``IMP_y_0``
     - ``imports_0``
   * - ``Va``
     - ``V_a_0``
     - ``extensions_0``
   * - ``Ea``
     - ``E_a_0``
     - ``extensions_0``
   * - ``EY``
     - ``E_y_0``
     - ``extensions_0``
   * - ``Xa``
     - ``X_a_0``
     - ``total_activity_0``
   * - ``Xc``
     - ``X_c_0``
     - ``total_demand_0``

Activities and final demand share ``accounts``; factors and satellites share
``extensions``. Category filters select the variables' coordinates.
``extensions_0`` has **77 value-added records and 84 CO2 records**. It excludes
the value-added/final-demand block because the settings declare no ``VY`` input.
``VY`` and ``IMP_c`` are zero in this case and are not mapped.

Synchronise the mapped domains, preserving retained members' attributes and
the unrelated region/scenario domains. If classifications change, complete
the new members' categories in ``sets.xlsx`` before exporting.

.. code-block:: python

   report = db.to_cvxlab(
       model_settings="per cvxlab/model_settings.xlsx",
       path="per cvxlab",
       sync_sets=["products", "accounts", "extensions"],
       mapping={
           "sets": {
               "Commodity_from": "products", "Commodity_to": "products",
               "Activity_from": "accounts", "Activity_to": "accounts",
               "Consumption category_to": "accounts",
               "Factor of production_from": "extensions",
               "Satellite account_from": "extensions",
           },
           "matrices": {
               "S": "make_0", "U": "use_0", "Yc": "use_0",
               "IMP_a": "imports_0", "IMP_Y": "imports_0",
               "Va": "extensions_0", "Ea": "extensions_0", "EY": "extensions_0",
               "Xa": "total_activity_0", "Xc": "total_demand_0",
           },
       },
   )
   report["written_cells"]

The output is ``sets.xlsx`` and ``input_data/input_data.xlsx`` inside
``per cvxlab/``. Six baseline tables are populated. ``delta_make``, ``delta_use``
and ``delta_imports`` are unmapped scenario templates: values remain blank and
CVXLab applies ``blank_fill=0`` when loading. MARIO does not generate policy shocks.

The baseline tables have no scenario dimension. The prepared scenario labels
are ``reference``, ``domestic_power``, ``power_mix`` and ``mixed_case``.
Inactive accounts, including Nuclear, remain in the data. A receiving model
using inverse diagonal output matrices must handle zero-output accounts before
solving; no epsilon is added here.

Continue with the `CVXLab modelling tutorial <https://cvxlab.readthedocs.io/en/dev/tutorials/input_output_analysis_mario/0_main.html>`_
to specify the shocks and solve the receiving model. See the
`to_cvxlab guide <https://www.marioproject.com/en/latest/user_guide/inspection/to_cvxlab.html>`_
for the general mapping and export behaviour.

Source attribution
------------------

Stadler et al. (2021), *EXIOBASE 3*, version 3.8.2,
`Zenodo DOI 10.5281/zenodo.5589597 <https://doi.org/10.5281/zenodo.5589597>`_,
distributed under CC-BY-SA-4.0, observation year 2022. This example extracts
Italy, separates imports, aggregates classifications and sums the selected CO2
and value-added accounts, retaining the original flows and absolute emissions.

The receiving configuration retains its separate Apache 2.0 licence in
``per cvxlab/LICENSE``. Keep the data acknowledgement and configuration licence
when sharing the materials.
