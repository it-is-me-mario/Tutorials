Tutorial site maintenance
========================

Sources and ownership
---------------------

``versions.json`` selects content refs for Latest at the root and Dev under
``/dev/``. The publisher reads each catalogue, notebook, guide and material at
the selected commit. Source notebooks remain in their canonical repositories.
Both channels use the publisher's presentation and pinned shared theme.

``versions-manifest.json`` records the publisher and resolved source commits.
Each channel retains its own ``source-manifest.json`` and downloads.
``docs-versions.json`` records HTML pages and anchors for the Latest/Dev selector.
Its native links open each channel home without scripts; a missing counterpart
falls back to that home. The floating control opens upward above the footer.

Preview is retired. Its old HTML routes redirect to their matching Latest page
(or Dev for a Dev-only page), preserving the query string and fragment. These
small redirect pages have no duplicate data or downloads and are excluded from
the channel inventories. Check old links to merged tutorials as well.

``catalog.json`` owns the tutorial routes, summaries, source repositories and
material lists. Edit each notebook in its listed source repository. The build
creates temporary render and download copies under ``_build``; these copies are
excluded from Git. The source repository's history and original URLs remain the
permanent record.

When renaming a tutorial route, retain its former slugs in the entry's
``aliases`` list. The publisher redirects their overview and notebook pages
within each channel, preserving browser query strings and fragments. Retired
Preview URLs also resolve to the canonical destination. Aliases are excluded
from search and the version selector's document inventory. Verify old root,
Dev and Preview links, anchors, native fallbacks and the new source-folder
action after moving files; aliases must not collide with current routes.
If a heading changes, ``anchor_aliases`` can map a former index/notebook
fragment to its current heading. Check the actual rendered destination:
nbsphinx can discard raw HTML anchors from Markdown cells.

``collections`` combines related source entries into one tutorial page and one
catalogue card. Each part has a heading and stable anchor. Its notebook retains
its original route, source revision and download hash; former overview routes
redirect to the corresponding section. Keep the parts' methods and input years
explicit when they differ. Check the combined explanations, relocated image and
download links, redirects and search entries together.
Repeated source/revision links must remain independent RST links when a
collection combines different repositories; their shared label must not
register conflicting named targets. Check both destinations in strict builds.

Describe the public workflow independently of private collaboration: explain
the receiving model, its settings and mapping rather than naming who supplied
the files. Keep legitimate source and licence attribution.

Use descriptive titles and concrete summaries. Avoid repeating the summary in
an introductory slogan or restating setup instructions after every section.
Keep units, data requirements, attribution and interpretation limits visible.
All channels use the three named authors in ``conf.py`` for their copyright.

An optional ``guide`` names an RST explanation from the notebook's source and
revision. The publisher includes a generated ``.rst.inc`` copy in the landing
page and records its hash. Keep the full calculation in the notebook companion.
Set ``guide_includes_downloads`` when the guide places its own Tutorial materials
section. Include ``:download:`` links using the material basenames. The publisher
keeps the notebook toctree hidden. The link/download checker verifies the
guide's links and every material hash alongside the rendered notebook.

For a single working-folder ZIP, register it in ``materials`` and set
``notebook_archive`` with its source ``file`` and notebook ``member`` path.
Keep the canonical notebook separately in Git for rendering and editing.
The publisher rejects a ZIP whose notebook differs from that canonical source;
the checker verifies the linked archive and its notebook member against the
recorded source hashes. The archive retains canonical, output-free notebook
bytes; its provenance is the enclosing source manifest, whereas standalone
notebook downloads also carry publication metadata.

The shared MARIO theme is imported at the full commit recorded in the catalogue.
Review its templates, CSS, scripts and logo assets together when updating that
commit. ``conf.py`` supplies this site's navigation and search index. The footer
override supplies links to the main MARIO site. ``_static/tutorials.css`` owns
notebook layout adaptations and the uniform two-column tutorial cards, which
stack on narrow screens.

The catalogue's ``databases`` registry owns source names and optional logo
filenames. Each tutorial lists its database keys; collection cards combine
their members' keys without duplicates. Logos and their credits come from the
pinned shared-theme revision. Keep names visible when no logo is available.
Check each card's source list against its notebooks and inspect wrapping,
logo contrast and the single link per card on desktop and narrow screens.

The tutorial overview's ``Put your hands on`` action opens the source notebook's
GitHub folder so readers can obtain its code and supporting files. Latest uses
main for Tutorials-owned sources. Dev uses its selected source commit, and
external sources follow the catalogue's ref. Verify folder paths with spaces
and repository-root notebooks when changing this action.

The catalogue's ``title`` is used consistently on the index, overview and rendered
notebook. ``category`` supplies the subject label. Do not add a second question
heading above the title. ``partner: cvxlab`` identifies joint tutorials with the
official light/dark logo variants from the shared theme; their provenance is
recorded in ``cvxlab-logo-source.json``. Tutorials belongs inside Resources in
the common header. Keep each card a single native link and retain all source
revision and companion links when changing its layout.

``source_format: mario`` imports a complete worked RST guide and its notebook
from a pinned MARIO commit. The builder removes the source page's title and
metadata, relocates topic/API links to the matching documentation channel and
copies figures from that same commit. Figure hashes are recorded with the guide.
The rendered notebook receives equivalent link/image adjustments; its downloadable
companion preserves every original source cell. Code cells and calculations are
unchanged. The shared theme's ``mario_site`` module supplies only the cards,
steps and disclosure directives, while the shared theme template supplies the global header. Tutorials retains
its own Latest and Dev routes and links to the main site's Model Gallery.
Keep the original documentation addresses working when adding a guide to this
catalogue, and route the Examples index to the corresponding tutorial pages.

``build.py`` resolves each external ref once per build. All files belonging to
that source use that same commit. ``source-manifest.json`` records the publisher,
theme, source commits and source/download hashes. Notebook cleaning preserves
every source cell and removes stored outputs. Calculations are executed and
verified separately when maintaining the source tutorial.

Local verification
------------------

Install Pandoc and the dependencies in ``requirements.txt``, then run from the
repository root::

   python -m pip install -r site/requirements.txt
   python -m unittest discover -s site/tests -v
   python site/build.py
   python site/check.py _site
   python -m http.server 8767 --directory _site

Keep the clean CI build passing with these requirements alone. IPython supplies
the notebook's ``ipython3`` syntax lexer, including cells containing magics.

The publisher reads committed source objects. For a local content preview,
commit the changes on an isolated branch and use ``--latest-ref HEAD``.
To preview that same snapshot in both channels, supply a local
``--resolved-sources`` plan whose channel records select that commit;
keep the public ``versions.json`` refs unchanged. Check the preview manifest
and downloaded notebook against the intended source commit before review.

Review the index, each notebook, all companion downloads, the source-revision
links, desktop/mobile navigation and dark/light themes. Compare code cells in
published companions with their canonical source. Report notebook calculations
separately from rendering and publication checks.

Check that links among the main documentation, Tutorials and Database Explorer
use the current tab when updating the shared theme.
Check that the last explicit light/dark choice follows those links and is
restored when returning through browser history or to an already open page.
The shared theme owns this preference; do not add a separate site default.

Review all channel homes, a shared tutorial page and any channel-specific exercise.
Check the selector, same-page/anchor switching, fallback, download hashes and
navigation to the corresponding MARIO and Explorer channel. Run the source
calculations separately when changing a notebook. The website build renders
and cleans notebooks without executing their calculations.
When replacing a development install with a published release, verify the PyPI
distribution and install it into a clean environment outside the source checkout.
Run the notebook through its optional export path and check the corresponding
Latest documentation links before updating the published installation command.
For paired tutorials, compare the introductory structure, problem statement,
materials and scenario assumptions with the identified counterpart revision.
Verify reference-share denominators against the model's activity filters and
account for secondary production explicitly. Keep preparation order aligned
between the guide and notebook.

The supply-use companion notebook owns the teaching narrative and code.
After editing it, run ``python site/generate_supply_use_guide.py`` (Pandoc
required) to refresh ``overview.rst``. The publisher supplies the shared title and summary once, renders RST and
does not execute the notebook. The generator preserves every code cell in
order, adds the materials download role and places the exported figures beside
their plotting code. It also produces a deterministic working-folder ZIP from
its explicit input-file list. Compare the rendered Python blocks with the
notebook cells and verify the archive members, workbooks and figure downloads
after building. Regenerate both outputs whenever a bundled input changes;
the publisher tests reject stale RST or ZIP contents. The RST generator
normalizes Pandoc bullet padding. Compare ZIP member bytes rather than the
compression stream when checking generation across zlib versions.
Use MARIO Database Explorer's Overview, Sectoral coverage, Geographical
coverage and Extensions views to explain source selection from model
requirements. Keep catalogue summaries focused on the task rather than the
chosen database or country. Scope the selected emissions explicitly; a
combustion-only indicator excludes separate process accounts and must not
be described as total CO2. Compare the changed satellite values separately
from economic flows and factor-of-production values.

The supply-use materials provide one ZIP with a ready-to-use working_folder:
notebook and aggregation workbook at its root, model_settings.xlsx and its
licence under cvxlab/. Keep the explanatory file list on the page, with one
materials download link. Source archives and generated sets/input tables are
not bundled. The notebook supplies member classifications
through to_cvxlab(set_data=...). Keep the aggregation workbook in native MARIO
form, with no CVXLab reporting columns. Additional reporting groups belong in
CVXLab sets; the receiving example omits their optional declarations. Check
that all required categories remain populated; no seed sets workbook is downloaded.
Delegate environment creation to the current CVXLab tutorial and retain a direct
link to its Environment setup section. When the counterpart uses fictitious
inputs, distinguish those materials from the empirical MARIO export. Begin
database exploration with the native MARIO Excel export and verify its imports. Keep the export as one direct ``db.to_cvxlab(...)``
call with inline classifications, without teaching helper functions or
intermediate configuration/report variables. Test from a fresh working folder containing only
the documented inputs; pre-existing sets or input_data can hide missing
configuration. Preserve the user's revised cell sequence, replacing only
personal paths and outdated material instructions. Register only figures still
generated by those cells. The guide generator recognises working_folder-based
figure paths.

The supply-use preparation tutorial ends at ``to_cvxlab``. Start with the
modelling question and database-selection criteria, then keep download,
parsing, any regional extraction, aggregation, inspection and CVXLab export
in the guide and notebook in the same order. Do not reintroduce scenario
calculations, a MARIO continuation, flat-export instructions or superseded
electricity corrections when refreshing its materials.

When changing the economic source, review productive and satellite domains
together with the receiving settings. Read the monetary units from each
payload rather than assuming matching SUT and IOT units. Compare national
blocks with independent source sums, including domestic/imported purchases
for every product and buyer in intermediate use and final demand. Keep
whole-economy aggregation choices distinct from technology-specific choices.
Verify grouped intensities as sum of emissions / sum of output and retain
absolute source emissions. Keep material source-allocation limits visible;
an optional disclosure can explain the denominator effect in more detail.
Classify mixed biomass/waste and unclassified generation explicitly and do
not create positive production for an inactive source technology.
For import-substitution examples, distinguish gross imports from net trade and
check the sign against an independent energy balance for the same year. Keep
monetary and energy denominators explicit. A positive import cell alone does not
establish that the country is a net importer. Test the actual import-row index
when adding inspection selectors; product-classified import rows need not have
the productive matrices’ regional MultiIndex.

Use one native MARIO aggregation workbook without presentation restyling.
Map source labels directly to the destination groups, keeping one-to-one English
labels for classifications that are not aggregated. Verify preserved numerical
values and compatible import-row labels after aggregation. Update the
catalogue's database identity and logo with the source change. Pin a verified
MARIO source snapshot while the required parser is unreleased; replace that
installation only after the published package has passed the same workflow.
Test optional aggregation-template generation on the unaggregated database:
source rows must match its classifications and destination cells must be blank.
Keep the generated template separate from the filled tutorial mapping. Execute
new inspection examples and verify that they leave the exported reference intact.
When changing satellites, select them with ``keep_extensions`` and synchronize
the shared receiving domain with ``to_cvxlab(sync_sets=["extensions"])``.
The default export retains existing members. Preserve every factor-of-production
component's value, documenting any explicit grouping, and compare economic flows.
When productive classifications change, synchronise their mapped receiving sets
as well as the satellite domain and provide compatible set attributes. Package additional selections in separate
folders with their own notebook, native aggregation workbook and receiver.
Register each current downloadable variant archive in the catalogue. Keep
historical source variants distinct from the current economic database rather
than presenting them as interchangeable satellite selections. Check that each
archive's files match its folder, units remain explicit, and overlapping emissions totals
are not presented as additive components. Execute each selection through actual
CVXLab loading and compare its unchanged economic coordinates with the base case.

When final receiving sets are supplied, seed the receiver with their complete
workbook before exporting. Once adopted, keep ``sets.xlsx`` as the single
classified receiver workbook, used and updated by the export. Remove obsolete
seed copies and their delivery instructions; check the notebook, README and
archive together. Compare every sheet's member order, nullable filters,
reporting groups and scenario labels with that source after export and actual
CVXLab loading. Match the aggregation workbook's satellite rows to the explicit
``keep_extensions`` selection; a workbook from a broader selection is not a
compatible substitute. Use the same portable notebook in the workshop and
published materials, and check the paths in code cells as well as prose. Keep
the source cache outside Git and distinguish declared blank-fill inputs from
missing mapped data in the export report.

Keep the receiving workbooks unchanged while ``to_cvxlab()`` is running.
Its commit guard rejects concurrent changes; retry with the current files
after external edits or cloud-file updates have finished.

When a tutorial supplies a ZIP, its committed receiving directory and archive
are one package; compare their files byte for byte. For individual configuration
downloads, compare each workbook with its committed source. Check workbook modes after copying materials
from cloud storage; retain the repository's regular-file modes. Preserve the
supplied settings' equations, variables, filters and table keys; a newly constructed input-only container is
not evidence that the supplied model accepts the data. Execute the notebook
through ``to_cvxlab`` and compare every reference input by coordinates, then
load the actual workbooks into CVXLab SQLite. Check the configuration's declared
blank-fill for unmapped delta templates and report undeclared nonzero source
blocks explicitly. Distinguish input loading from solving an analysis model.
Keep source attribution and the receiving configuration's licence alongside
the supplied configuration and in its archive when one is provided.
Check the export mapping table against the actual settings' input-variable
definitions and coordinate filters. Use Database, table, scenario and matrix
as defined in MARIO; distinguish the exported MARIO baseline from any CVXLab
scenario label. Unmapped delta templates and CVXLab's blank-fill setting must
be described separately from the values written by MARIO.
The official source cache remains outside Git. A preserved local cache is needed
to reproduce an exact satellite vintage; the public notebook downloads current
observations for its selected year.

Known zero matrices can be omitted from the exercise's explicit CSV list.
Review that list, the committed files, archive and guide together. Preserve
zero blocks required inside a populated receiving table's coordinate domain.

Publication and external refreshes
---------------------------------

The workflow in ``.github/workflows/pages.yml`` publishes pushes to main after
tests, the strict Sphinx build and local-link/download checks. Pull requests build
and verify the site. GitHub Pages must be enabled using the Actions build mode.
The workflow reads the site's current address from GitHub Pages settings, so
switching between the project URL and its custom domain uses the same build.

The hourly refresh compares the channels' source refs and external revisions.
Public deployment runs on main and publishes all channels in one artifact.
After promoting feature work, channels can share main until another content
ref is selected. Before deleting integrated branches, update every channel
ref and any branch-specific workflow triggers that still refer to them.
Verify the merged ancestry, then check the public manifests and a manual
publication after deletion so refreshes continue using existing refs.

MRIO disaggregation's notification workflow invokes this publication through
``workflow_dispatch``. Configure its ``TUTORIALS_PUBLISH_TOKEN`` repository secret
with a fine-grained token whose selected repository is Tutorials and whose only
additional repository permission is Actions read/write. Its default Metadata
read permission supplies repository identity. Keep that credential in the source
repository's Actions secret store.

The separate ``.github/workflows/refresh.yml`` hourly check also detects changes
in registered external refs and requests publication when the deployed manifest
differs. GitHub can delay scheduled runs and disables schedules on inactive public
repositories. Keep the publisher in its separate push/dispatch workflow so an
inactive schedule cannot disable ordinary publication. Check the Actions history
when auditing refreshes; use the manual publication action for an immediate
rebuild. A frozen workshop edition can select a tag or full commit in the catalogue.

Before merging, inspect the branch rules, PR checks and reviews. After publication,
check the deployed manifest against the intended commits, open representative
public pages and download the notebooks and supporting files. A local preview
does not verify the published site.

Configure a custom domain in GitHub Pages after its DNS CNAME resolves to the
organization's GitHub Pages hostname. Verify the HTTPS certificate and enable
HTTPS enforcement once GitHub has provisioned it. Main MARIO navigation changes
belong in its own documentation migration.
