# Ibrahim S.-HGIS-2026

A Spatial Approach to the Petitioning Mechanism in the Ottoman Empire,
1649–1650

Ibrahim Sert

The story has two parts. The first presents the research design: the question,
the sources and the comparative projects. The second explains the web portal and
the data pipeline that carry out the design.

The images of the original StoryMap are not included in this file; their
captions are kept as *Figure* notes.

**Live dashboard:** [Ottoman HGIS Web Explorer (1649–1650)](https://themanjisrt.github.io/Hist_GIS_2/)

## Local Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

[requirements](requirements.txt)

Open <http://127.0.0.1:5000> in a browser. The root-level `index.html` is retained for static hosting.

## Contents

Part 1. Research Design

1. [Project Journal][toc-project-journal]
1. [What is a Şikayet and a Şikayet Defteri?][toc-sikayet]
1. [Comparative HGIS Review][toc-comparative]
1. [Project Rationale][toc-rationale]
1. [Work Flow][toc-work-flow]
1. [First Outcomes of the Project][toc-first-outcomes]

Part 2. The Web Portal and the Automated Data Pipeline

1. [Project Journal: From a Hand-Edited Page to a Data-Driven
   Portal][toc-portal-journal]
1. [Why a research portal instead of ArcGIS Pro][toc-portal-rationale]
1. [First Outcomes, updated: seven linked tables][toc-seven-tables]
1. [Steps 1–5: data layer, Python pipeline, Flask server, front end,
   GitHub][toc-data-layer]
1. [Data quality][toc-data-quality]
1. [Adding a new decree, limitations and next steps][toc-new-decree]
1. [Future Plans][toc-future-plans]
1. [Sources][toc-sources]
1. [Project Glossary][toc-glossary]

[toc-project-journal]: #project-journal
[toc-sikayet]: #what-is-a-şikayet-and-a-şikayet-defteri
[toc-comparative]: #comparative-hgis-review
[toc-rationale]: #project-rationale
[toc-work-flow]: #work-flow
[toc-first-outcomes]: #first-outcomes-of-the-project
[toc-portal-journal]: #project-journal-from-a-hand-edited-page-to-a-data-driven-portal
[toc-portal-rationale]: #why-a-research-portal-instead-of-arcgis-pro
[toc-seven-tables]: #first-outcomes-updated-seven-linked-tables
[toc-data-layer]: #step-1-data-layer-one-place-to-enter-data
[toc-data-quality]: #data-quality-what-the-new-pipeline-found-and-fixed
[toc-new-decree]: #adding-a-new-decree-limitations-and-next-steps
[toc-future-plans]: #future-plans-a-research-portal-for-all-petitions-and-their-decrees
[toc-sources]: #sources
[toc-glossary]: #project-glossary

---

## Part 1. Research Design

### Project Journal

In 1649, the Ottoman Empire underwent a significant bureaucratic transformation,
separating complaint registers from the *Mühimme Defterleri* (Imperial Registry)
and institutionalizing a unique class of registers known as *Şikayet Defterleri*
(Registers of Complaint). This particular class of registers continued until
1742, at which point the government localized them according to their respective
regions (şikayet ahkam defterleri).

**Figure: Map of the Ottoman Empire. Figure: Şikayet Defteri 1649–1650.**

In this project, by focusing on the *1 numaralı Şikayet Defteri* (Register of
Complaint no. 1), I will be analyzing the spatial aspect of the registers. No. 1
has 860 registers, which came from different parts of the empire between 1649
and 1650 (h. 1059–1060). However, I focused on 60 entry of these registers to
examine the capastiy of the project. The main goal of the project can be divided into two branches.

In the first branch, the project aims to determine the geography of the
complaints on the map and indicate a density map via ArcGIS. By visualizing the
spatial density of the complaints, the project will contribute to the broader
global history of petitioning research and emphasize the Ottoman context, which
was overlooked by the historians. This branch will question which part of the
empire was more connected to Istanbul, where the sultan and his court were
based.
        **update: While the geography of the petitions holds an importance (still), utilizing only one register was not helpful to emphasize the geography.**

The second branch of the project will determine who was able to send petitions
and complaints to the imperial capital. In theory, everyone in the empire,
Muslim or non-Muslim, Ottoman or non-Ottoman, merchant or artisan, elite or
villager, had the right to send a petition to Istanbul; however, this project
will center on the practice of sending petitions.

**Figure: The first page and entries of the no. 1 Şikayet Defteri.**

Register of Complaint no. 1 (A.{DVNSŞKT.d...1) will serve as the primary source
and dataset of this project and will make a draft for a global, detailed,
complex, and broad future study.

The project's objectives are consistent with the growing international academic
interest in the petitioning mechanism. Notably, research groups in England and
the United States are actively engaged in producing scholarship on early modern
and modern petitioning. By contributing to this global historiography, the
project ultimately aims to highlight the interconnected historical development
of petitions.

### What is a Şikayet and a Şikayet Defteri?

A *şikayet* is a complaint or petition sent to the imperial capital, and a
*Şikayet Defteri* is the register in which the imperial decrees issued in
response were recorded. From 1649 these registers were kept apart from the
*Mühimme Defterleri*, and the class continued until 1742. The register contains
only the decrees and verdicts, not the petitions themselves, which is why the
project studies a part of the petitioning mechanism and not the whole process.
This section of the story will be developed further to explain how the registers
came about, what limits applied to them, who was able to write a petition, and
how the global and local literature treats the subject.

### Comparative HGIS Review

#### Mapping Ottoman Epirus (MapOE)

The project "Mapping Ottoman Epirus" (MapOE) is designed and coordinated by Ali
Yaycioglu, Antonis Hadjikyriacou, Erik Steiner, and Fatma Öncel, under the
auspices and with the support of the Stanford University Center for Spatial and
Textual Analysis, in collaboration with the Institute of Historical
Research-National Hellenic Research Foundation. The project aims to understand
how the Ottoman Empire operated across a vast geography extending from Southeast
Europe to the Middle East, encompassing Muslims, Christians, Jews, and other
religious/social groups. Throughout the centuries, the Ottoman Empire built
unique institutions and developed an administrative methodology to address the
needs of both the Imperial Palace and the Sultan's subjects. After World War
One, the Empire divided into 30 nation-states. Due to its profound impact on
culture, politics, economy, and institutions, understanding the Ottoman Empire
remains crucial.

**Figure: Mountainsides in the Ottoman Epirus (elevation map).**

The project primarily focuses on Western Greece and Southern Albania, where
Ioannina (Yanya) and Vlorë (Avlonya) are two important Ottoman cities at the
entrance to the Adriatic Sea. In the Age of Revolution (1750–1850s), Ali Pasha
of Ioannina (1742–1822) established a regional authority in Ioannina when
revolutionary movements weakened imperial authority. He secured his authority
and filled the power vacuum by bringing local elites, rural communities, guilds,
and merchants into his patronage network. At the heart of his rule was a
financial credit system that tied these different groups together through shared
debts and financial obligations, creating a tightly connected political and
economic order centered around his power.

The project aims to put diverse archival material into dialogue by using the
digital tools of spatial and textual analysis with a big data approach. In order
to understand regional order and operations, the project visualizes three
layers: infrastructural, relational, and eventual. Given that Epirus is
surrounded by the Adriatic Sea and Pindus Mountains, the relationship between
the terrain, infrastructure, and political power, which determines the
geography, holds crucial importance. The project used digital elevation models
to map slope and elevation across the region. Mountains were defined as any
terrain over 500 meters with a slope steeper than 5%. As a result, 74% of
eighteenth-century Ottoman Epirus was calculated to be mountainous. Ali Pasha
built his career as the overseer of the mountains, and he established mountain
routes for better transportation of military and goods. With georeferencing,
MapOE is bridging geography and economy.

**Figure: Environment, Topographies, and Infrastructure.**

The Mapping Ottoman Epirus (MapOE) project builds a historical gazetteer (a
geographic dictionary of place names) using primary archival sources to enable
digital, spatial mapping of the Ottoman Empire by utilizing the Ali Pasha
Collection of Papers at the Gennadius Library Archives containing 1500 military,
diplomatic, administrative, and private documents between 1789 and 1822. The
data indicated 1957 unique sites across Epirus and the broader Ottoman Empire.

**Figure: Gazetteer of Ali Pasha Archive.**

The project, also, included sources from Ottoman Imperial Archives (BOA) in
Istanbul, which emerged from 5000 documents.

#### The 1832/33 Ottoman Property Survey of Cyprus

**Figure: The first triangulated survey of Cyprus by Kitchener.**

The project named The 1832/33 Ottoman Property Survey of Cyprus (Economy,
Environment, and Landscape in the Cypriot Longue Durée), supervised by Christos
Chalkias and co-supervised by Antonis Hadjikyriacou, funded by the Sylvia
Ioannou Charitable Foundation, and hosted by Harokopio University, examines
long-term structural changes across Ottoman and British Cyprus using Digital
Humanities tools. The project aims to conduct the first comprehensive analysis
of the 1832/1833 Ottoman property survey (*temettü defteri*) of Cyprus within a
cross-examination via three historical datasets (the 1572 Ottoman Fiscal Survey,
the 1833 Kitchener Map of Cyprus, and the 1931 British Agricultural Census)
across a 350-year time span.

This extensive time span and power shift from the Ottoman Empire to the British
Empire caused methodological challenges for the project team, the sources to
measure different metrics ranging from 16th-century crop yields (in-kind tithes)
and 19th-century individual property values to cartographic land cover and
20th-century village-level agricultural totals. The definition of the land area
unit (*dönüm* or *skala*) changed constantly over time and space, varying from
2,528 m² in local Cypriot usage to multiple shifting standards under Ottoman
(919 m²) and British administrations (ranging between 985 m² and 1,337 m²). In
order to manage these problems, the team adopted an object-oriented data model
by using Python and Django. These two tools allowed the team to deal with almost
232,000 entries and 1,100 taxonomic categories. Integration of the HGIS to the
project made linking georeferencing historical maps and individual tax,
property, and agricultural datasets possible.

Both Mapping Ottoman Epirus (MapOE) and The 1832/33 Ottoman Property Survey of
Cyprus are pioneering Digital Humanities projects that transform complex,
localized Ottoman archival records into dynamic, spatialized historical
datasets. MapOE explores local patronage networks, credit regimes and mountain
geography during the era of Revolutions to understand the basis of autonomous
power. The Cyprus project, by contrast, adopts a longue durée perspective,
examining structural changes in property and landscape over three and a half
centuries from the Ottoman to the British period. Though temporally and
thematically distinct, each project shows how combining Historical GIS (HGIS)
and structured databases can challenge conventional state-centric narratives and
expose the complex economic, social and physical dimensions of imperial rule at
a regional scale.

MapOE provides a spatial context to understand how physical distance and terrain
shape regional connectivity to Istanbul. This enables me to trace the density of
complaints from the *1 Numaralı Şikâyet Defteri* in relation to imperial
communication networks. At the same time, the object-oriented database of the
Cyprus project provides a technical model for the classification and
standardization of the various socio-religious identities, occupations, and
places of the 860 petitions.

### Project Rationale

The project, *A Spatial Approach to the Petitioning Mechanism in the Ottoman
Empire, 1649–1650*, seeks to discover the Ottoman Empire's legal and
bureaucratic system in play. Instead of examining the theoretical
legal-bureaucratic framework, solely focusing on archival sources on paper, the
project aims to visualize it on a map to be able to understand the practice. The
primary source, Register of Complaint no. 1, will be used to provide necessary
datasets for the project. Given that the Register of Complaints only contains
the decrees and verdicts, not the petitions written by the subjects, that are
given by the Sultan, the Grand Vizier, or the imperial council (*Dīvân-ı
Hümâyūn*), the project will not argue to understand a total process of the
petitioning mechanism but a part of the mechanism. Instead, it isolates two
fundamental operational questions: who possessed the capacity and agency to
submit a petition, and where these petitions originated geographically. These
two basic questions will lead to the project to the main question, which is
whether the Ottoman Empire provides necessary data to the global historiography
of the petitioning mechanism, which focuses particularly on Western Europe.

Mapping these two factors offers a clearer picture of how far imperial justice
actually extended. It helps reveal who was able to access the system, looking at
differences in religion, gender, socio-economic status, and geography, and
identifies the specific regions where local complaints successfully made it to
the central government. By examining distance, travel routes, and where
petitions cluster, the project explores how the central authority projected its
power and how subjects living on the edges of the empire sought legal relief.

Ultimately, this work connects the Ottoman experience to a broader global
conversation about early modern petitioning. Historians studying Europe and
North America often view petitioning as a key tool for state-building, political
negotiation, and defining citizenship, yet the Ottoman Empire is rarely included
in these discussions. By applying a spatial lens to the petitioning mechanism,
this project provides concrete evidence from outside Western Europe, using
Register No. 1 to build a flexible model that shows how geographical data can
reshape our understanding of governance, connectivity, and power in the early
modern world.

In the end the project will be placed into the global historiography of the
petitioning mechanism, which consists of "The Power of Petitioning in
Seventeenth-Century England" by Brodie Waddell (2024), "Petitions and
Petitioning in Europe and North America: From the Late Medieval Period to the
Present" by Richard Huzzey, Maartje Janse, Henry Miller, Joris Oddens, and
Brodie Waddell (2025), "The Power of Petitioning in Early Modern Britain" by
Brodie Waddell and Jason Peacy (2024), and "Origins of Democratic Culture:
Printing, Petitions, and the Public Sphere in Early-Modern England" by David
Zaret (2000). The aforementioned studies and projects focused on the European
and North American experience of petitioning mechanisms and did not utilize
digital humanities tools. My project will contribute to the field by adding the
Ottoman Empire's experience and by utilizing digital humanities.

### Work Flow

I will begin my two-month workflow by structuring archival data in *1 numaralı Şikayet Defteri* into a master dataset. I will extract
essential variables for spatial mapping: record identification, dates,
settlement origins, complaint categories, petitioner status, and petitioner
demographics (gender, confession, social class). To prevent delays, I will
cross-reference Ottoman place names using Dictionary of *Dictionary of Ottoman Geographical Place Names with Sources (T.C. Cumhuriyet Devlet Arşivleri Başkanlığı 2020)*.

During the second phase, I will import my geocoded dataset into ArcGIS Pro to
create a dynamic point layer with demographic and thematic attributes. I will
then plot complaint locations onto a basic base map of the Ottoman Empire,
focusing on straightforward geographic mapping.

In the third phase, I will execute core spatial analytics in ArcGIS Pro. For my
first research branch, I will generate spatial heatmaps of complaint origins,
identifying geographical clusters of legal connectivity and legal dead zones.
For my second branch, I will perform spatial cross-tabulations comparing
petitioner demographics against geographic locations, mapping petitions by
non-Muslims, women, and commoners relative to *menzil* routes and urban centers
to evaluate practical agency.

In my final two weeks, I will synthesize my empirical GIS findings with global
historiography on early modern petitioning, comparing them with works by Brodie
Waddell, David Zaret, and Richard Huzzey. I will articulate how spatial analysis
and the Ottoman experience challenge Eurocentric narratives linking petitioning
to Western state-building and democratic public spheres. Finally, I will
assemble my interactive ArcGIS StoryMap, integrating dynamic web maps, primary
register images, and analytical text, and export my clean geocoded dataset as an
open-access file.

> **Note:** ArcGIS Pro runs only on Windows and could not be run on my MacBook.
> The mapping and analysis steps of this workflow are therefore carried out in a
> browser-based research portal. The reasons and the result are explained in the
> section *Why a research portal instead of ArcGIS Pro* below.

### First Outcomes of the Project

The project began to bear fruit after the first entries were registered and the
initial dataset was created. Three tables, `petitioner_table`, `receiver_table`,
and `locations_table`, support the project, and each is linked to the others
through the foreign key `decree_id`. The `petitioner_table` stores petitioners'
names, titles, genders, complaints, and dates. The `petitioners_table`'s main
responsibility is to cover information regarding the petitioner and help
researchers to conduct micro-histories, which connect the petitioning mechanism
to global examples of it. Who had the right to write a petition is still, and
will be, the main question of this project for a long time.

Every petition has a receiver, as it has a petitioner. In the `receiver_table`,
`receiver_id` and `receiver_title` will be registered in order to understand the
legal and bureaucratic procedures and nature of the petitions. Tracing the
decrees that were issued regarding petitions proves a certain pattern in
legal-bureaucratic-administrative processes in the Ottoman Empire. Who received
imperial decrees, and are there any exceptions in the system? These are the
questions that `receiver_table` asks. `Location_table` will serve as the main X,
Y coordinate table to indicate the necessary point on the map that contains the
specific `decree_id`, petitioner, and receiver information.

> For mor information please check the data entry guide.
>[Data Entry Guide](DATA_ENTRY_GUIDE.md)

However, when the amount of data increases, the points on the map multiply; it
gets harder to understand the context and main idea of the map. To avoid
misunderstanding, the project will restrict itself to a quarter of the
complaints register (no. 1) until a better data structure and format are
developed in the project.

The data structure has since grown from three tables to seven (see *First
Outcomes, updated* below).

---

## Part 2. The Web Portal and the Automated Data Pipeline

### Project Journal: From a Hand-Edited Page to a Data-Driven Portal

The project has moved from a hand-edited web page to a data-driven research
portal: I now type records into a spreadsheet, and the website, map and charts
rebuild themselves from it.

In the first version of the portal, every record sat inside the JavaScript of
the dashboard. Adding one decree meant editing code line by line, which cannot
work for a register of 860 decrees. The new design separates the data from the
website. The work is described below in five steps:

1. **Data layer:** one place to enter data (CSV files, an Excel workbook, or a
   Google Sheet).
1. **Python pipeline:** a script that reads, cleans and checks the data and
   writes one JSON file.
1. **Flask server:** a small program that serves the site and refreshes the JSON
   when the data changes.
1. **Front end:** the HTML, CSS and JavaScript that draw the map, charts,
   filters and tables from that JSON.
1. **Publishing:** a GitHub repository that rebuilds the data on a schedule and
   hosts the site.

### Why a research portal instead of ArcGIS Pro

The work plan above relied on ArcGIS Pro for the point layer, the density
heatmaps, the cross-tabulations and the final StoryMap. ArcGIS Pro, however,
runs only on Windows, and my MacBook cannot run it. Without access to the
software, the plan could not be carried out as written.

Instead of waiting for a different computer, I moved the same questions into a
research portal that runs in any web browser, on macOS or any other system. The
portal is built with open tools (Python, Leaflet, Chart.js) that do not need a
license or a Windows machine. The table shows how each planned ArcGIS Pro step
is handled.

- **Dynamic point layer:** Interactive map with one marker per location. A popup
  shows the decree, petitioner and receivers.
- **Density heatmaps:** A switchable heatmap layer and a button that fits the
  map to the filtered points.
- **Cross-tabulations:** Filters for complaint type, defendant status, eyalet
  and claim size, with charts that update with each filter.
- **Open-access dataset:** CSV export of filtered decrees and of each table; the
  data is public in the repository.
- **Interactive web maps:** The portal itself, together with this story.

The change has three further benefits. Anyone with a browser can explore the
data, without special software. New records appear in the map and charts as soon
as they are entered in the spreadsheet. And the data and code are kept in a
public repository, so every step can be inspected and reused.

The portal does not replace every function of a full GIS. Analyses that need
dedicated spatial tools, such as measuring distances to *menzil* routes and
urban centers, are not yet part of it. The GIS master CSV
(`ottoman_decrees_gis_master.csv`) is still produced with each analysis run, so
the data can be taken into any GIS software later.

### First Outcomes, updated: seven linked tables

The first version had three tables. The database now has seven, all linked by
the foreign key `decree_id`. The original three still hold the archival record;
the four new ones hold the analysis. Counts below are the rows the portal uses
after cleaning (blank spreadsheet rows removed).

- **`petitioners` — 53 rows.** Petitioner name, title, gender (male / female /
  group), complaint subject, month and year. Own key: `decree_id`.
- **`locations` — 75 rows.** Modern place, Ottoman receiver place, latitude and
  longitude; one decree can have several places. Own key: `location_id`.
- **`receivers` — 100 rows.** Officials who received the decree (Kadi, Pasha,
  Vizier, ...). Own key: `receiver_id`.
- **`defendants` — 52 rows.** The accused party, its category and status. Own
  key: `defendant_id`.
- **`financial_claims` — 52 rows.** Sums in guruş and akçe, with a normalized
  value (1 guruş = 80 akçe). Own key: `claim_id`.
- **`admin_hierarchy` — 53 rows.** Eyalet, sancak, kaza and village of each
  decree. Own key: `hier_id`.
- **`resolutions` — 52 rows.** Type and summary of the imperial directive. Own
  key: `resolution_id`.

The tables hold decrees 1 to 57 of Register no. 1 (53 petitioner rows, since
some numbers are not in the dataset). Decree 57 does not yet have rows in
`defendants`, `financial_claims` and `resolutions`; the portal shows
placeholders for it until they are entered.

### Step 1. Data layer: one place to enter data

The only thing I edit now is a table. A setting file, `config.json`, tells the
project which of three sources to read, so the same website works with any of
them.

- **CSV files** (`csv`): Seven files in `data/source/`, one per table. The local
  server updates after I save a file.
- **Excel** (`excel`): `data/source/portal_data.xlsx`, with seven sheets. The
  local server updates after I save the workbook.
- **Google Sheets** (`google_sheets`): A seven-tab sheet shared as "anyone with
  the link can view." It updates within five minutes, or immediately through a
  refresh link.

Three rules keep the tables consistent:

- **One decree, one row per table.** A new decree gets a row in each of the
  seven tables with the same `decree_id`. `locations` and `receivers` may have
  several rows per decree.
- **IDs are automatic.** I leave `location_id`, `receiver_id`, `claim_id` and
  the other ID columns empty; the pipeline numbers them.
- **Column names never change.** The workbook has the same headers as the CSV
  files, and `petitioner_gender` has a drop-down (male, female, group) to
  prevent spelling variants.

The workbook is generated from the CSV files by one command, so the three
sources always start from identical data.

### Step 2. Python pipeline: from spreadsheet to one JSON file

Four scripts in the `scripts/` folder do the data work, using the pandas
library.

- **`export_data.py` — rewritten:** Reads the chosen source, cleans and checks
  it, and writes `data/processed/dashboard_data.json`.
- **`make_excel_template.py` — new:** Builds `portal_data.xlsx` with seven
  sheets, styled headers and a gender drop-down from the CSV files.
- **`analyze.py` — unchanged (three tables):** Joins petitioners, locations and
  receivers; writes the GIS master CSV, SQLite database and three charts.
- **`export_excel.py` — unchanged:** Saves each CSV as a separate Excel file.

`export_data.py` is the heart of the system. It works in six stages:

1. **Read** the tables from CSV, Excel or the Google Sheet, as plain text so
   that nothing is silently converted.
1. **Check the columns.** If a required column is missing, it stops and names
   the table and column.
1. **Clean.** It trims spaces, treats `null` as empty, removes blank spreadsheet
   rows, turns `1.0` into `1`, and gives a new number to any empty ID.
1. **Apply project rules.** `woman` becomes `female`; `normalized_gurus` is
   calculated as guruş + akçe / 80 when empty; the year `1059` becomes a number
   while `1058 / 1059` stays text; map points with missing or impossible
   coordinates are left off the map.
1. **Validate.** It warns about duplicate IDs, a `decree_id` that has no
   petitioner, and decrees that lack a row in a table. A strict mode turns
   warnings into a failure.
1. **Write** the JSON to a temporary file and then replace the old one, so the
   website never reads a half-written file.

The Google Sheets reader downloads each tab as CSV through Google's public
export address. It gives a clear message if the ID is wrong or the sheet is not
shared. `analyze.py` still reads only the original three tables; extending it to
all seven is a planned step.

### Step 3. Flask server: keeping the site up to date

`app.py` is a small Flask program that serves the web page and the data. In the
first version it only sent a static JSON file. Now it also checks whether the
data has changed before each request.

- **CSV or Excel source:** if a source file is newer than the JSON, the server
  rebuilds the JSON before answering.
- **Google Sheets source:** the JSON is rebuilt when it is older than
  `refresh_seconds` (five minutes by default).
- **Failure is safe.** If the sheet cannot be reached or a file is broken, the
  server keeps sending the last good JSON and records the error, so the public
  page does not break.

Two helper addresses support the work:

- **`/api/refresh`:** Forces an immediate rebuild after I edit the data.
- **`/api/status`:** Shows each table's row count, validation warnings, last
  sync time and last error.

The server runs locally with `python app.py` and opens at
`http://127.0.0.1:5000`.


### Step 4. Front end: how the page draws itself

The browser side has three files. None of them contains research data any more;
they only describe how to display whatever the JSON holds.

#### `index.html`: the page structure

It is a skeleton with empty containers that JavaScript fills. From top to
bottom:

- **Title band** with buttons for language (English / Türkçe), light or dark
  mode, and CSV export, plus three view tabs.
- **Four KPI cards:** total decrees, total claimed guruş, most frequently
  accused category, and active locations.
- **Filter panel:** free-text search, complaint type, defendant status, eyalet,
  and a guruş range.
- **Three views:** (1) the map with the decree register and a dossier of the
  selected decree, (2) four analytic charts, (3) an explorer for the seven
  tables.

The page loads four open libraries: Leaflet (maps), Chart.js (charts),
topojson-client (country borders) and Lucide (icons).

#### `static/dashboard.css`: the look

The design is called "Charter": navy and brass on a cream background, with a
matching dark mode. Colors and sizes are stored as variables at the top of the
file, so a change there restyles the whole site. The layout adapts at two widths
(1120 px and 640 px), buttons are at least 44 px tall, keyboard focus is clearly
outlined, and animations switch off for readers who ask their system to reduce
motion.

#### `static/dashboard.js`: the behavior

The script is organized in 16 numbered sections:

- **Sections 1 and 3:** Holds the seven tables, joins them by `decree_id` into
  one record per decree (`buildMasterDecrees`), and sorts complaints into seven
  standard categories.
- **Sections 4 and 5:** Provides English and Turkish labels and stores
  application state (language, theme, filters and selected decree).
- **Sections 6 and 7:** Reads colors from the stylesheet and draws the density
  heatmap on a canvas without an extra plug-in.
- **Section 8:** Builds the map with country borders and fills filter menus and
  the legend from the data.
- **Section 9:** Applies filters and recalculates the KPI cards.
- **Section 10:** Draws one marker per location with a popup, toggles the
  heatmap and fits the map to the filtered points.
- **Section 11:** Shows the decree register and the selected decree's dossier.
- **Section 12:** Draws four Chart.js charts, each with a table version of the
  same numbers.
- **Section 13:** Provides the seven-table explorer and its CSV export.
- **Sections 14 and 15:** Switch views, theme and language; export filtered
  results; and remember the user's settings.
- **Section 16:** Loads the JSON, then builds the filters, map, charts and
  tables.

Because every menu option, marker, chart bar and table row is computed from the
loaded data, a new decree or a new eyalet in the spreadsheet appears in the
filters, on the map and in all charts without touching these files.

#### What I changed to make the page data-driven

1. Removed all embedded data rows from `dashboard.js` and replaced the seven
   hard-coded tables with empty ones that are filled from the JSON.
1. Moved the joining step into a function (`buildMasterDecrees`) that runs after
   the data arrives. Before, it ran too early, so the downloaded data never
   reached the screen.
1. Made the page request the JSON without browser caching, so a fresh edit shows
   on the next reload.

The map, charts and tables are accessible without sight of the map: the register
and an expandable text table list every location, and each chart has a data
table. Filter and selection changes are announced to screen readers. This has
not been checked with a screen-reader user yet.

### Step 5. Publishing and automation: GitHub

The project lives in a public GitHub repository,
[themanjisrt/History_GIS_2026_Research_Portal](https://github.com/themanjisrt/History_GIS_2026_Research_Portal/tree/main).
Everything described above is in it: the data, the scripts, the web files, and
one automation file.

- **Version history.** Every change to the data or code is saved with a date, so
  earlier states of the dataset can be recovered and cited.
- **Scheduled sync.** `.github/workflows/sync-data.yml` is a GitHub Actions
  workflow. It runs `export_data.py` every hour, whenever a file in
  `data/source/` or `config.json` changes, and on demand, and then saves the new
  JSON in the repository.
- **Source setting.** `config.json` currently points to the Google Sheet, so the
  hourly run pulls the latest spreadsheet rows.
- **Static hosting.** The page only needs the HTML, CSS, JavaScript and JSON
  files, so it can also be published as a static site with GitHub Pages, where
  it reads the same JSON.

The flow is therefore: I edit the Google Sheet, the workflow refreshes
`dashboard_data.json`, and the website shows the new records without any change
to the code. The Flask server is used on my own computer for testing; the hosted
site does not run Python.

Because the Sheet is readable by anyone with its link, the data in it is public.
That fits a project whose final goal is an open-access dataset.

### Data quality: what the new pipeline found and fixed

Moving the data out of the code exposed eight problems in the earlier version.
They are corrected in the pipeline, so they do not return when new data is
added.

- **Four tables were typed into JavaScript.** New data needed code edits. The
  tables moved to CSV files and Google Sheet tabs.
- **The page joined tables before the JSON arrived.** JSON data never reached
  the screen. The join now runs in `buildMasterDecrees` after loading.
- **Decree 57 was missing from the page.** The page showed 52 instead of 53
  decrees. It now shows all rows in the data.
- **Ayşe Hatun's gender was entered as `woman`, while the dataset uses
  `female`.** The database and gender chart counted her as male. Sync now
  normalizes `woman` to `female`, so the chart counts her as female.
- **Blank spreadsheet rows:** Two in `locations` and six in `receivers` created
  empty records and map points. Cleaning now removes them.
- **`decree_id` values written as `1.0`:** They created inconsistent keys. The
  pipeline converts them to whole numbers.
- **Years exported as `1059.0`:** This caused incorrect dossier and CSV
  displays. Years remain integers; `1058 / 1059` remains text.
- **Decree 57 has no defendant, claim or resolution rows:** The page shows
  placeholders, and a sync warning lists these missing rows until they are
  entered.

The warnings are the project's data-quality log: each sync reports duplicate
IDs, decrees without a petitioner, and decrees missing from any table. A test
decree (58) in the Google Sheet currently triggers such a warning.

### Adding a new decree, limitations and next steps

Adding a decree now takes six steps and no code:

1. Open the Google Sheet (or the CSV or Excel file).
1. Add one row to `petitioners` with the next `decree_id`.
1. Add rows with the same `decree_id` to `locations` (with latitude and
   longitude) and `receivers`.
1. Add one row each to `defendants`, `financial_claims`, `admin_hierarchy` and
   `resolutions`. Leave the ID columns empty.
1. Wait for the hourly sync, or run `export_data.py` (or open `/api/refresh` on
   the local server) to see the result at once.
1. Read the sync warnings and correct anything they list.

#### Limitations

The register has 860 decrees, but the dataset currently covers decrees 1 to 57,
in line with the plan to start with about a quarter of the register. The portal
covers the mapping, filtering and charting parts of the original ArcGIS Pro
plan, but not distance analysis to *menzil* routes. `analyze.py` still uses
three tables. Map and chart rendering and screen-reader use still need a check
on the published site.

#### Next steps

- Enter the missing rows for decree 57 and complete or delete the test
  decree numbered 58.
- Extend `analyze.py` and the GIS master file to all seven tables.
- Add the route and distance analysis from the original work plan, in the portal
  or in a GIS program that runs on my computer.
- Publish the dataset as an open-access file with the final version of the site.
- Grow the portal beyond Register no. 1 into a research portal for all petitions
  and the decrees written about them (see *Future Plans*).

### Future Plans: A Research Portal for All Petitions and Their Decrees

Register no. 1 is only the starting point. The same structure (seven linked
tables, a spreadsheet as the single place of entry, and a portal that rebuilds
itself) is not tied to one register. In the future, this project can grow into a
research portal for all petitions and for the decrees written about them. The
*Şikayet Defterleri* that followed Register no. 1 up to 1742 could be added as
new decrees in the same tables, and other series that record petitions and the
answers to them could be linked in the same way. Because every record is stored
with its place, petitioner, receiver, defendant, claim and resolution,
researchers could search and compare petitions across registers, regions and
periods, and the density maps, filters and charts would update with each new
batch of data. The Google Sheet and the public repository also make it possible
for other historians to contribute rows or reuse the data. Together, this would
turn the project from a study of one register into a shared, open research
infrastructure for the Ottoman petitioning mechanism.

---

## Sources

- **Primary source:** *1 Numaralı Şikâyet Defteri* (Register of Complaint no.
  1), H. 1059–1060 / 1649–1650 CE. Türkiye Cumhuriyeti Cumhurbaşkanlığı Devlet
  Arşivleri Başkanlığı (Presidency of State Archives), A.DVNSŞKT.d...1.
- **Place names:** Türkiye Cumhuriyeti Cumhurbaşkanlığı Devlet Arşivleri
  Başkanlığı. *Kaynaklarıyla Osmanlı Coğrafyası Yer Adları Sözlüğü* (Dictionary
  of Ottoman Geographical Place Names with Sources). Istanbul: T.C.
  Cumhurbaşkanlığı Devlet Arşivleri Başkanlığı, 2020.
- Boundary data in the web portal: Natural Earth (public domain).
- Comparative projects: Mapping Ottoman Epirus (MapOE); The 1832/33 Ottoman
  Property Survey of Cyprus.

---

## Project Glossary

### A. Ottoman and historical terms (Turkish → English)

- ***1 Numaralı Şikâyet Defteri* — Register of Complaint no. 1:** The project's
  primary source (1649–1650, 860 entries).
- ***Akçe* — Akçe (asper):** The basic small silver coin and unit of account
  (`amount_akce`).
- **BOA (Başbakanlık Osmanlı Arşivi) — Ottoman Imperial Archives:** The Ottoman
  archive in Istanbul.
- ***Defter* — Register, ledger:** A bound book of official records.
- **Devlet Arşivleri Başkanlığı — Presidency of State Archives:** The Turkish
  state archive holding the register; full name: T.C. Cumhurbaşkanlığı Devlet
  Arşivleri Başkanlığı.
- ***Dîvân-ı Hümâyûn* — Imperial Council:** The empire's highest council, which
  issued decrees with the Sultan and Grand Vizier.
- ***Dönüm* / *skala* — Land area units:** Units whose size changed over time
  and place.
- ***Eyalet* — Province:** The largest Ottoman provincial unit (`eyalet`
  column).
- ***Guruş* — Piaster, coin (kuruş):** Ottoman silver coin; 1 guruş = 80 akçe in
  this project (`amount_gurus`).
- ***Hatun* — Lady, woman (title):** A title used after a woman's name, as in
  Ayşe Hatun.
- **Hicrî (H.) — Hijri (Islamic) calendar:** The lunar calendar of the sources;
  H. 1059–1060 corresponds to 1649–1650 CE.
- ***Hüküm* (pl. *hükümler*) — Decree, verdict:** An order issued by the central
  government; one record in the register (`decree_id`).
- ***Kadı* (Kadi) — Judge:** Provincial judge and local administrator of
  justice; a frequent receiver of decrees.
- ***Karye* — Village:** The smallest settlement unit in the administrative
  hierarchy.
- ***Kaynaklarıyla Osmanlı Coğrafyası Yer Adları Sözlüğü* — Dictionary of
  Ottoman Geographical Place Names with Sources:** The reference used to
  identify place names.
- ***Kaza* — Judicial district:** The area of a *kadı* (judge); a subdivision of
  a *sancak*.
- ***Menzil* — Post station; imperial post-road system:** Stations for couriers
  and official travel; planned as a reference for distance analysis.
- ***Mühimme Defterleri* — Registers of Important Affairs (Imperial Registry):**
  Registers of imperial orders, from which complaint registers were separated.
- ***Nefs* — Self, essence (on its own); *nefs-i kaza*: the center of a
  *kaza*:** On its own,
  *nefs* does not mean "town center"; it gains that meaning when completed by a
  following word, as in *nefs-i kaza* (e.g., the center of the *kaza* of
  İznikmid). In `karye_or_nefs`, it marks the district center rather than a
  village.
- ***Paşa* (Pasha) — Pasha, governor or senior official:** A high-ranking
  official, often a provincial governor.
- ***Sadrazam* (Vizier) — Grand Vizier:** The Sultan's chief minister.
- ***Sancak* — District, sub-province:** A subdivision of an *eyalet*.
- ***Şikâyet* (Şikayet) — Complaint, petition:** A complaint or petition sent
  to the imperial capital by a subject.
- ***Şikâyet Defteri* — Register of Complaint:** A register of decrees issued in
  response to complaints; separated from the *Mühimme Defterleri* in 1649.
- ***Temettü defteri* — Register of income and property survey:** A fiscal
  survey of property and income, such as the 1832/33 Cyprus survey.
- **Yanya / Avlonya — Ioannina / Vlorë:** Ottoman names of two cities in Epirus
  discussed in the MapOE project.

### B. Research and GIS terms

- **ArcGIS Pro:** Desktop GIS software that runs only on Windows.
- **ArcGIS StoryMap:** A web tool for telling a story with maps, text and
  images; the format of the original story.
- **Defendant:** The accused party in a complaint.
- **Digital elevation model (DEM):** A grid of terrain heights used to calculate
  elevation and slope.
- **Digital Humanities:** Using computational tools in humanities research.
- **Gazetteer:** A geographic dictionary of place names and their locations.
- **Georeferencing / geocoding:** Giving a place or an old map real-world
  coordinates.
- **GIS:** Geographic Information System: software and methods for storing,
  mapping and analyzing spatial data.
- **Heatmap (density map):** A map that shows where points are concentrated.
- **HGIS (Historical GIS):** Geographic information science applied to
  historical sources.
- **Latitude / longitude (`lat`, `long`):** Coordinates of a place on Earth.
- **Longue durée:** A long-term view of history over centuries.
- **Micro-history:** A close study of small cases (here, single petitions and
  petitioners).
- **Open access:** Data or publications that anyone can use freely.
- **Petitioner:** The person or group who submitted the complaint.
- **Petitioning mechanism:** The system by which subjects sent petitions to the
  ruler and received answers.
- **Point layer:** A map layer in which every record is a point.
- **Receiver:** The official who received the decree (e.g., a *kadı* or pasha).
- **Resolution (directive):** The answer or order given in the decree.