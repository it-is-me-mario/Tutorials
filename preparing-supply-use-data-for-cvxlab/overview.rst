Prepare the data for an economy-wide model of changes in Italy's electricity
supply. The modelling question determines the source database, its accounting
representation and the aggregation. This tutorial follows that preparation
through to classified sets and input tables for CVXLab.

See `MARIO table formats <https://www.marioproject.com/en/latest/get_started/table_formats.html>`_
for the structure and axes of a supply-use table.

.. _problem-statement:

.. admonition:: Problem statement

   Compare the reference economy with alternative configurations that replace
   electricity imports with domestic supply, change the domestic generation
   mix, or combine these changes. The quantities of interest are domestic value
   added, product imports and CO2 emissions from production activities.
   All configurations use the same reference year.

   The data must distinguish products from producing activities, electricity
   from other products, and domestic purchases from imports. A common
   electricity product must retain more than one group of producers, with
   compatible CO2 accounts.

   The `paired CVXLab tutorial <https://cvxlab.readthedocs.io/en/dev/tutorials/input_output_analysis_mario/0_main.html>`_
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
``aggregation.xlsx`` in that working folder. The readable companion is
available as :doc:`Notebook <notebook>`.

.. rubric:: Installation

Use a dedicated Python 3.12 environment with MARIO 1.3.6 and the CVXLab release
used by the receiving configuration:

.. code-block:: bash

   conda create -n mario_cvxlab_tutorial python=3.12 pip
   conda activate mario_cvxlab_tutorial
   python -m pip install "mariopy==1.3.6" "cvxlab==1.0.1b1" jupyterlab
   python -m jupyter lab

Database selection
------------------

Start from the requirements of the model:

* A monetary SUT retaining distinct products and producing activities.
* Italy's domestic uses and product-level imports, including final demand.
* Explicit electricity-generation activities that can supply one electricity
  product after aggregation.
* CO2 accounts aligned with the producing activities.
* Public source files for a reproducible reference year and release.

.. list-table:: Matching the data to the problem
   :header-rows: 1
   :widths: 20 45 35

   * - Candidate
     - Relevant characteristics
     - Consequence
   * - ISTAT national SUT
     - Domestic/imported uses and compatible satellite accounts. Electricity,
       gas, steam and air conditioning share one activity at the available
       resolution.
     - Supports national SUT preparation, but requires additional
       disaggregation to change generation technologies.
   * - EXIOBASE monetary SUT
     - Distinct products and activities, 12 electricity-generation activities
       and matching industry-level satellite accounts.
     - Supports the generation groups and national extraction needed here.

Choose `EXIOBASE 3.8.2 <https://doi.org/10.5281/zenodo.5589597>`_, whose monetary
SUT and matching industry-by-industry IOT are public. Use the IOT to attach
satellite flows to the SUT's activities; the economic database remains a SUT.

Use 2019 as the reference year. The release notes identify it as the last year
with updated aggregate fossil CO2. Detailed energy accounts are updated through
2015, so 2019 still contains estimated detail. More recent tables alone do not
remove the anomalous electricity coefficients in this release. See the
`source notes <https://zenodo.org/records/5589597/files/readme.txt?download=1>`_.

.. _prepare-the-reference-system:

Database download
-----------------

Download the 2019 monetary SUT and its matching ``ixi`` IOT. The two compressed
files require about 1 GB. MARIO verifies their published checksums and reuses
valid cached archives. ``extract=False`` retains the ZIP files for parsing.

.. code-block:: python

   import mario

   mario.download_exiobase3(
       path="source_data", years=2019, table="SUT", version="3.8.2", extract=False,
   )
   mario.download_exiobase3(
       path="source_data", years=2019, table="IOT", system="ixi",
       version="3.8.2", extract=False,
   )

The source archives are downloaded separately from the tutorial materials.

Database parsing
----------------

Read the SUT and attach satellite flows from the matching IOT. The global
database has 163 activities and 200 products in each of 49 regions.
``calc_all=False`` keeps this first step focused on reading the source blocks.

.. code-block:: python

   db = mario.parse_exiobase_sut(
       path="source_data/MRSUT_2019.zip",
       add_extensions="source_data/IOT_2019_ixi.zip",
       year=2019,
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

The question concerns Italy's domestic economy and import requirements.
Extract Italy and retain foreign purchases by product, summing over origin
countries:

.. code-block:: python

   db.to_single_region(
       "IT",
       trade_resolution="aggregate",
       imports_by="commodity",
       import_representation="separate",
   )

``U`` and ``Yc`` contain domestic intermediate uses and final demand.
``IMP_a`` and ``IMP_Y`` contain their imported counterparts, separately from
value added. Domestic exports remain in final demand. Foreign production
impacts are outside this national representation.

Keep the five CO2 source accounts used in this example. They are non-overlapping
gas-mass accounts; their sum excludes the separate biogenic-waste CO2 row.
All factors of production are retained:

.. code-block:: python

   db.keep_extensions([
       "CO2 - combustion - air",
       "CO2 - non combustion - Cement production - air",
       "CO2 - non combustion - Lime production - air",
       "CO2 - agriculture - peat decay - air",
       "CO2 - waste - fossil - air",
   ])

This example uses CO2 in kg, rather than a characterised GHG total or a
life-cycle emission factor.

.. _translate-the-classifications:
.. _reference-system:

Aggregation
-----------

Aggregate the whole economy to keep the receiving model manageable. Retain
energy-intensive manufacturing, hydrocarbon extraction/refining, transport
and the main service groups, while combining less relevant detail within
agriculture, manufacturing, mining and services.

The result has **18 products and 19 activities**, with 7 final-demand
categories, one value-added account and one CO2 account. This is a general
productive aggregation, with an additional choice about generation detail.
The workbook records every source-to-destination assignment.

All 12 electricity products become one product, ``Electricity``. The original
generation activities form two groups:

.. list-table:: Electricity-generation activities
   :header-rows: 1
   :widths: 38 62

   * - Group
     - Native technologies
   * - Low-carbon power generation
     - Nuclear, hydro, wind, solar PV, solar thermal, marine and geothermal.
   * - Fossil fuel power generation
     - Coal, gas, petroleum, biomass and waste, and electricity nec.

Biomass and waste is a mixed account with direct CO2 emissions, so it remains
in the Fossil fuel power generation group. Nuclear has zero production in
Italy's source data;
its grouping does not activate a new producer. Steam/heat and electricity
transmission/distribution remain separate activities and products. Other
industries can still supply electricity as a secondary product.

The 12 original factor-of-production rows are all summed into ``Value added``.
The five selected CO2 rows become ``CO2 emissions``. The three export
categories produced during extraction are combined into ``Exports``.
These operations preserve the values in their source accounts. Imports follow
the same commodity groups as domestic uses.

``aggregation.xlsx`` is already filled in. To define another classification,
generate a separate blank template from the unaggregated database:

.. code-block:: python

   db.get_aggregation_excel(
       path="my_aggregation.xlsx",
       levels=["Activity", "Commodity", "Consumption category",
               "Factor of production", "Satellite account"],
   )

Fill each ``Aggregation`` column and use that file in ``aggregate()``.
Repeated labels combine source items; one-to-one labels rename them. The
receiving CVXLab set attributes must also match any new labels. Template
generation is optional for the supplied case. See the
`get_aggregation_excel API <https://www.marioproject.com/en/latest/api_document/mario.Database.get_aggregation_excel.html>`_.

Apply the completed workbook:

.. code-block:: python

   db.aggregate(
       io="aggregation.xlsx",
       levels=["Activity", "Commodity", "Consumption category",
               "Factor of production", "Satellite account"],
       calc_all=False,
       zero_output_epsilon=None,
   )

The grouping changes the model's resolution. It retains source emissions and
their allocation, including questionable small-technology accounts.
Independent changes within a group cannot be represented by its fixed
average coefficients.

.. mario-details:: Why aggregation changes an emission coefficient

   For a group of activities, the direct coefficient is:

   .. math::

      e_{g} = \frac{\sum_{a\in g} E_a}{\sum_{a\in g} X_a}.

   It is a production-weighted average of the source coefficients. A very
   small monetary output can make a ratio large even when absolute emissions
   are modest. Grouping an activity with larger producers can reduce this
   sensitivity, at the cost of technological detail.

   In Italy's 2019 source, PV has approximately EUR 3.35 million of output and
   5.58 million kg CO2, giving 1.668 kg CO2/EUR. Solar thermal has about
   EUR 18 of output and 0.196 Mt CO2. After aggregation, the low-carbon
   activity's coefficient is approximately 0.036 kg CO2/EUR.

   All of the solar-thermal emissions remain in the grouped account. The
   lower coefficient therefore does not establish that the source allocation
   is correct. A detailed PV or solar-thermal scenario would need further
   source validation and, where justified, a documented correction.
   A constant group coefficient represents the reference composition of
   that group. The notebook compares output, absolute CO2 and intensity
   before and after aggregation, including undefined coefficients at zero
   output.

.. _explore-the-reference:

Explore the database
--------------------

Use ``get_index()`` for classifications and ``query()`` for matrices as pandas
objects. ``db.get_index("Activity")`` lists the 19 activities;
``db.get_index("Consumption category")`` lists the seven final-demand groups.

Monetary values are in **EUR**, as declared by the SUT payload. CO2 is in
**kg**. The matching IOT's monetary core uses million EUR, but this workflow
attaches its absolute satellite flows without using its monetary
coefficients. The source values are not rescaled. Inspect ``db.units``
before comparing quantities.

Supply by activity and product
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

``S`` is 19 by 18, with activities on rows and products on columns. ``U`` has
the reverse axes. The combined ``Z`` is 37 by 37 and ``X`` has 37 rows;
these views retain both productive classifications. The database remains a SUT.

.. figure:: supply_2019.png
   :alt: Italy's aggregated supply matrix, with activities on rows and products on columns.

   The supply matrix retains multiple producers of Electricity. Values are
   shown in billion EUR on a logarithmic colour scale; zero cells are blank.
   :download:`Download figure <supply_2019.png>`.

For example, retrieve transport activities' supplied products:

.. code-block:: python

   db.query("S").xs("Transport activities", level="Item")

Use ``db.query("U").xs("Transport activities", level="Item", axis=1)``
to inspect its domestic purchases instead.

Domestic inputs, imports and value added
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

For each activity, domestic intermediate inputs, imported intermediate inputs
and value added reconcile with output up to source rounding:

.. code-block:: python

   import pandas as pd

   activity_inputs = pd.DataFrame({
       "Domestic intermediate inputs": db.query("U").sum(axis=0),
       "Imported intermediate inputs": db.query("IMP_a").sum(axis=0),
       "Value added": db.query("Va").sum(axis=0),
   })
   activity_inputs.index = activity_inputs.index.get_level_values("Item")
   activity_inputs

``IMP_a`` is separate from ``Va``. ``IMP_Y`` contains final-demand imports
and is outside this activity cost breakdown.

.. figure:: activity_inputs_2019.png
   :alt: Domestic intermediate purchases, imports and value added by activity.

   Production costs by activity in billion EUR. All original value-added
   components are retained in the grouped account.
   :download:`Download figure <activity_inputs_2019.png>`.

Electricity supply
~~~~~~~~~~~~~~~~~~

Select the common electricity product and calculate each producer's share:

.. code-block:: python

   electricity = db.query("S").xs("Electricity", level="Item", axis=1).sum(axis=1)
   electricity.index = electricity.index.get_level_values("Item")
   electricity_shares = electricity / electricity.sum() * 100
   electricity_shares[electricity_shares != 0].sort_values(ascending=False)

The denominator includes all domestic suppliers, including secondary
electricity production from other activities. These are monetary value
shares. A physical generation mix in kWh, such as a policy target, requires
an explicit valuation assumption before being used as monetary supply shares
in the receiving analysis.

.. figure:: electricity_supply_2019.png
   :alt: Each activity's share of Italy's domestic electricity supply in monetary terms.

   Electricity supply shares in monetary terms, including secondary producers.
   :download:`Download figure <electricity_supply_2019.png>`.

CO2 accounts and coefficients
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

``Ea`` contains activity emissions and ``EY`` direct final-demand emissions,
both in kg CO2. Inspect them separately:

.. code-block:: python

   db.units["Satellite account"]
   db.query("Ea").loc["CO2 emissions"].sort_values(ascending=False)
   db.query("EY").loc["CO2 emissions"]

The activity columns of ``e`` contain direct monetary coefficients in
kg CO2/EUR:

.. code-block:: python

   db.query("e").xs("Activity", level="Level", axis=1)

These coefficients are distinct from life-cycle factors and total upstream
footprints. The notebook also compares selected native and aggregated
activity coefficients.

.. _impact-continue-in-cvxlab:

Export to CVXLab
----------------

``per cvxlab/model_settings.xlsx`` defines the receiving sets, variables,
tables and equations. ``sets.xlsx`` supplies their classified members and
reporting groups. ``to_cvxlab()`` transfers the MARIO database's ``baseline``
values using the following mappings:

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
``extensions_0`` has 19 value-added records and 26 CO2 records. It has no
value-added/final-demand block because the settings declare no ``VY`` input.
The source ``VY`` and ``IMP_c`` blocks are zero in this case.

Write the data
~~~~~~~~~~~~~~

Synchronise the three mapped domains with the current MARIO database.
Attributes of retained members and the unrelated region/scenario sets are
preserved. If classifications change, complete the corresponding attributes
in ``sets.xlsx`` before exporting.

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
``per cvxlab/``, together with the model settings. The six baseline tables
contain the values exported by MARIO.

CVXLab scenario inputs
~~~~~~~~~~~~~~~~~~~~~~

``delta_make``, ``delta_use`` and ``delta_imports`` are unmapped scenario
templates. Their values remain blank; CVXLab supplies zeros using the
configuration's ``blank_fill=0`` when loading them. MARIO does not derive
or populate policy shocks. Inspect ``unmapped_tables`` and ``missing_values``
separately from missing coordinates in mapped data.

The prepared scenario labels are ``reference``, ``domestic_power``,
``power_mix`` and ``mixed_case``. The six baseline tables have no scenario
dimension. Continue with the
`CVXLab modelling tutorial <https://cvxlab.readthedocs.io/en/dev/tutorials/input_output_analysis_mario/0_main.html>`_
to define the shocks and solve the receiving model. See the
`to_cvxlab guide <https://www.marioproject.com/en/latest/user_guide/inspection/to_cvxlab.html>`_
for the general mapping and export behaviour.

Source attribution
------------------

Stadler et al. (2021), *EXIOBASE 3*, version 3.8.2,
`Zenodo DOI 10.5281/zenodo.5589597 <https://doi.org/10.5281/zenodo.5589597>`_,
distributed under CC-BY-SA-4.0. The source year is 2019. This example extracts
Italy, separates imports and aggregates classifications and CO2 accounts,
retaining source flows and absolute emissions in the grouped accounts.

Retain this acknowledgement and the receiver's included Apache 2.0 licence
when sharing the materials. The receiving configuration and EXIOBASE-derived
data have distinct source notices in the package's README.
