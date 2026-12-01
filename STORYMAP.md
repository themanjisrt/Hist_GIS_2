# A Spatial Approach to the Petitioning Mechanism in the Ottoman Empire (1649–1650)

### Contents
- [Part 1. Historiographical Rationale, Literature Review, and Initial Model](#part-1-historiographical-rationale-literature-review-and-initial-model)
  - [Project Overview & Grievance Context](#project-overview--grievance-context)
  - [Comparative HGIS Review](#comparative-hgis-review)
  - [Project Rationale](#project-rationale)
  - [Work Flow](#work-flow)
  - [First Outcomes of the Project](#first-outcomes-of-the-project)
- [Part 2. Web Portal and Automated Data Pipeline](#part-2-web-portal-and-automated-data-pipeline)
  - [System Architecture & Hardware Transition Justification](#system-architecture--hardware-transition-justification)
  - [First Outcomes, Updated: Seven Linked Tables](#first-outcomes-updated-seven-linked-tables)
  - [Step 1. Data Layer: One Place to Enter Data](#step-1-data-layer-one-place-to-enter-data)
  - [Step 2. Python Pipeline: From Spreadsheet to One JSON File](#step-2-python-pipeline-from-spreadsheet-to-one-json-file)
  - [Step 3. Flask Server: Keeping the Site Up to Date](#step-3-flask-server-keeping-the-site-up-to-date)
  - [Step 4. Front End: How the Page Draws Itself](#step-4-front-end-how-the-page-draws-itself)
  - [Step 5. Publishing and Automation: GitHub](#step-5-publishing-and-automation-github)
  - [Data Quality: What the New Pipeline Found and Fixed](#data-quality-what-the-new-pipeline-found-and-fixed)
  - [Adding a New Decree, Limitations, and Next Steps](#adding-a-new-decree-limitations-and-next-steps)
  - [Sources](#sources)

---

## Part 1. Historiographical Rationale, Literature Review, and Initial Model

### Project Overview & Grievance Context

In 1649, the Ottoman Empire underwent a significant bureaucratic transformation, separating complaint registers from the *Mühimme Defterleri* (Imperial Registry) and institutionalizing a unique class of registers known as *Şikayet Defterleri* (Registers of Complaint). This particular class of registers continued until 1742, at which point the government localized them according to their respective regions. A *şikayet* represents a formal petition or grievance submitted by subjects seeking central judicial intervention against local extortion, financial debt, illegal taxation, or administrative misconduct. Historically, everyone in the empire—Muslim or non-Muslim, Ottoman or non-Ottoman, merchant or artisan, elite or villager—held the theoretical right to submit a petition to Istanbul. By focusing on *1 numaralı Şikayet Defteri* (Register of Complaint no. 1), which contains 860 decrees issued between 1649 and 1650 (H. 1059–1060), this project evaluates the practical operation, spatial coverage, and accessibility of the Ottoman petitioning mechanism within global and local historiographical literature.

*Figure: Map of the Ottoman Empire. Figure: Şikayet Defteri 1649–1650.*

In this project, by focusing on the *1 numaralı Şikayet Defteri* (Register of Complaint no. 1), I analyze the spatial aspect of the registers. No. 1 has 860 registers, which came from different parts of the empire between 1649 and 1650 (h. 1059–1060). The main goal of the project can be divided into two branches.

In the first branch, the project aims to determine the geography of the complaints on the map and indicate a density map. By visualizing the spatial density of the complaints, the project will contribute to the broader global history of petitioning research and emphasize the Ottoman context, which was overlooked by historians. This branch will question which part of the empire was more connected to Istanbul, where the sultan and his court were based.

The second branch of the project will determine who was able to send petitions and complaints to the imperial capital. In theory, everyone in the empire, Muslim or non-Muslim, Ottoman or non-Ottoman, merchant or artisan, elite or villager, had the right to send a petition to Istanbul; however, this project will center on the practice of sending petitions.

*Figure: The first page and entries of the no. 1 Şikayet Defteri.*

Register of Complaint no. 1 will serve as the primary source and dataset of this project and will make a draft for a global, detailed, complex, and broad future study.

The project's objectives are consistent with the growing international academic interest in the petitioning mechanism. Notably, research groups in England and the United States are actively engaged in producing scholarship on early modern and modern petitioning. By contributing to this global historiography, the project ultimately aims to highlight the interconnected historical development of petitions.

### Comparative HGIS Review

#### Mapping Ottoman Epirus (MapOE)

The project "Mapping Ottoman Epirus" (MapOE) is designed and coordinated by Ali Yaycioglu, Antonis Hadjikyriacou, Erik Steiner, and Fatma Öncel, under the auspices and with the support of the Stanford University Center for Spatial and Textual Analysis, in collaboration with the Institute of Historical Research-National Hellenic Research Foundation. The project aims to understand how the Ottoman Empire operated across a vast geography extending from Southeast Europe to the Middle East, encompassing Muslims, Christians, Jews, and other religious/social groups. Throughout the centuries, the Ottoman Empire built unique institutions and developed an administrative methodology to address the needs of both the Imperial Palace and the Sultan's subjects. After World War One, the Empire divided into 30 nation-states. Due to its profound impact on culture, politics, economy, and institutions, understanding the Ottoman Empire remains crucial.

*Figure: Mountainsides in the Ottoman Epirus (elevation map).*

The project primarily focuses on Western Greece and Southern Albania, where Ioannina (Yanya) and Vlorë (Avlonya) are two important Ottoman cities at the entrance to the Adriatic Sea. In the Age of Revolution (1750–1850s), Ali Pasha of Ioannina (1742–1822) established a regional authority in Ioannina when revolutionary movements weakened imperial authority. He secured his authority and filled the power vacuum by bringing local elites, rural communities, guilds, and merchants into his patronage network. At the heart of his rule was a financial credit system that tied these different groups together through shared debts and financial obligations, creating a tightly connected political and economic order centered around his power.

The project aims to put diverse archival material into dialogue by using the digital tools of spatial and textual analysis with a big data approach. In order to understand regional order and operations, the project visualizes three layers: infrastructural, relational, and eventual. Given that Epirus is surrounded by the Adriatic Sea and Pindus Mountains, the relationship between the terrain, infrastructure, and political power, which determines the geography, holds crucial importance. The project used digital elevation models to map slope and elevation across the region. Mountains were defined as any terrain over 500 meters with a slope steeper than 5%. As a result, 74% of eighteenth-century Ottoman Epirus was calculated to be mountainous. Ali Pasha built his career as the overseer of the mountains, and he established mountain routes for better transportation of military and goods. With georeferencing, MapOE is bridging geography and economy.

*Figure: Environment, Topographies, and Infrastructure.*

The Mapping Ottoman Epirus (MapOE) project builds a historical gazetteer (a geographic dictionary of place names) using primary archival sources to enable digital, spatial mapping of the Ottoman Empire by utilizing the Ali Pasha Collection of Papers at the Gennadius Library Archives containing 1500 military, diplomatic, administrative, and private documents between 1789 and 1822. The data indicated 1957 unique sites across Epirus and the broader Ottoman Empire.

*Figure: Gazetteer of Ali Pasha Archive.*

The project, also, included sources from Ottoman Imperial Archives (BOA) in Istanbul, which emerged from 5000 documents.

#### The 1832/33 Ottoman Property Survey of Cyprus (Economy, Environment, and Landscape in the Cypriot Longue Durée)

*Figure: The first triangulated survey of Cyprus by Kitchener.*

The project named The 1832/33 Ottoman Property Survey of Cyprus (Economy, Environment, and Landscape in the Cypriot Longue Durée), supervised by Christos Chalkias and co-supervised by Antonis Hadjikyriacou, funded by the Sylvia Ioannou Charitable Foundation, and hosted by Harokopio University, examines long-term structural changes across Ottoman and British Cyprus using Digital Humanities tools. The project aims to conduct the first comprehensive analysis of the 1832/1833 Ottoman property survey (*temettü defteri*) of Cyprus within a cross-examination via three historical datasets (the 1572 Ottoman Fiscal Survey, the 1833 Kitchener Map of Cyprus, and the 1931 British Agricultural Census) across a 350-year time span.

This extensive time span and power shift from the Ottoman Empire to the British Empire caused methodological challenges for the project team, the sources to measure different metrics ranging from 16th-century crop yields (in-kind tithes) and 19th-century individual property values to cartographic land cover and 20th-century village-level agricultural totals. The definition of the land area unit (*dönüm* or *skala*) changed constantly over time and space, varying from 2,528 m² in local Cypriot usage to multiple shifting standards under Ottoman (919 m²) and British administrations (ranging between 985 m² and 1,337 m²). In order to manage these problems, the team adopted an object-oriented data model by using Python and Django. These two tools allowed the team to deal with almost 232,000 entries and 1,100 taxonomic categories. Integration of the HGIS to the project made linking georeferencing historical maps and individual tax, property, and agricultural datasets possible.

Both Mapping Ottoman Epirus (MapOE) and The 1832/33 Ottoman Property Survey of Cyprus are pioneering Digital Humanities projects that transform complex, localized Ottoman archival records into dynamic, spatialized historical datasets. MapOE explores local patronage networks, credit regimes and mountain geography during the era of Revolutions to understand the basis of autonomous power. The Cyprus project, by contrast, adopts a *longue durée* perspective, examining structural changes in property and landscape over three and a half centuries from the Ottoman to the British period. Though temporally and thematically distinct, each project shows how combining Historical GIS (HGIS) and structured databases can challenge conventional state-centric narratives and expose the complex economic, social and physical dimensions of imperial rule at a regional scale.

MapOE provides a spatial context to understand how physical distance and terrain shape regional connectivity to Istanbul. This enables me to trace the density of complaints from the *1 Numaralı Şikâyet Defteri* in relation to imperial communication networks. At the same time, the object-oriented database of the Cyprus project provides a technical model for the classification and standardization of the various socio-religious identities, occupations, and places of the 860 petitions.

### Project Rationale

The project, *A Spatial Approach to the Petitioning Mechanism in the Ottoman Empire, 1649–1650*, seeks to discover the Ottoman Empire's legal and bureaucratic system in play. Instead of examining the theoretical legal-bureaucratic framework, solely focusing on archival sources on paper, the project aims to visualize it on a map to be able to understand the practice. The primary source, Register of Complaint no. 1, will be used to provide necessary datasets for the project. Given that the Register of Complaints only contains the decrees and verdicts, not the petitions written by the subjects, that are given by the Sultan, the Grand Vizier, or the imperial council (*Dīvân-ı Hümâyūn*), the project will not argue to understand a total process of the petitioning mechanism but a part of the mechanism. Instead, it isolates two fundamental operational questions: who possessed the capacity and agency to submit a petition, and where these petitions originated geographically. These two basic questions will lead the project to the main question, which is whether the Ottoman Empire provides necessary data to the global historiography of the petitioning mechanism, which focuses particularly on Western Europe.

Mapping these two factors offers a clearer picture of how far imperial justice actually extended. It helps reveal who was able to access the system, looking at differences in religion, gender, socio-economic status, and geography, and identifies the specific regions where local complaints successfully made it to the central government. By examining distance, travel routes, and where petitions cluster, the project explores how the central authority projected its power and how subjects living on the edges of the empire sought legal relief.

Ultimately, this work connects the Ottoman experience to a broader global conversation about early modern petitioning. Historians studying Europe and North America often view petitioning as a key tool for state-building, political negotiation, and defining citizenship, yet the Ottoman Empire is rarely included in these discussions. By applying a spatial lens to the petitioning mechanism, this project provides concrete evidence from outside Western Europe, using Register No. 1 to build a flexible model that shows how geographical data can reshape our understanding of governance, connectivity, and power in the early modern world.

In the end the project will be placed into the global historiography of the petitioning mechanism, which consists of "The Power of Petitioning in Seventeenth-Century England" by Brodie Waddell (2024), "Petitions and Petitioning in Europe and North America: From the Late Medieval Period to the Present" by Richard Huzzey, Maartje Janse, Henry Miller, Joris Oddens, and Brodie Waddell (2025), "The Power of Petitioning in Early Modern Britain" by Brodie Waddell and Jason Peacy (2024), and "Origins of Democratic Culture: Printing, Petitions, and the Public Sphere in Early-Modern England" by David Zaret (2000). The aforementioned studies and projects focused on the European and North American experience of petitioning mechanisms and did not utilize digital humanities tools. My project will contribute to the field by adding the Ottoman Empire's experience and by utilizing digital humanities.

### Work Flow

I will begin my workflow by structuring archival data from the 860 decrees in *1 numaralı Şikayet Defteri* into a master dataset. I will extract essential variables for spatial mapping: record identification, dates, settlement origins, complaint categories, petitioner status, and petitioner demographics (gender, confession, social class). To prevent delays, I will cross-reference Ottoman place names using "Dictionary of Ottoman Geographical Place Names with Sources."

During the second phase, I will import my geocoded dataset into spatial mapping software to create a dynamic point layer with demographic and thematic attributes. I will then plot complaint locations onto a basic base map of the Ottoman Empire, focusing on straightforward geographic mapping.

In the third phase, I will execute core spatial analytics. For my first research branch, I will generate spatial heatmaps of complaint origins, identifying geographical clusters of legal connectivity and legal dead zones. For my second branch, I will perform spatial cross-tabulations comparing petitioner demographics against geographic locations, mapping petitions by non-Muslims, women, and commoners relative to *menzil* routes and urban centers to evaluate practical agency.

In my final phase, I will synthesize my empirical GIS findings with global historiography on early modern petitioning, comparing them with works by Brodie Waddell, David Zaret, and Richard Huzzey. I will articulate how spatial analysis and the Ottoman experience challenge Eurocentric narratives linking petitioning to Western state-building and democratic public spheres. Finally, I will assemble my interactive web portal, integrating dynamic web maps, primary register images, and analytical text, and export my clean geocoded dataset as an open-access file.

### First Outcomes of the Project

The project began to bear fruit after the first entries were registered and the initial dataset was created. Three tables, `petitioner_table`, `receiver_table`, and `locations_table`, support the project, and each is linked to the others through the foreign key `decree_id`. The `petitioner_table` stores petitioners' names, titles, genders, complaints, and dates. The `petitioner_table`'s main responsibility is to cover information regarding the petitioner and help researchers to conduct micro-histories, which connect the petitioning mechanism to global examples of it. Who had the right to write a petition is still, and will be, the main question of this project for a long time.

Every petition has a receiver, as it has a petitioner. In the `receiver_table`, `receiver_id` and `receiver_title` will be registered in order to understand the legal and bureaucratic procedures and nature of the petitions. Tracing the decrees that were issued regarding petitions proves a certain pattern in legal-bureaucratic-administrative processes in the Ottoman Empire. Who received imperial decrees, and are there any exceptions in the system? These are the questions that `receiver_table` asks. `location_table` will serve as the main X, Y coordinate table to indicate the necessary point on the map that contains the specific `decree_id`, petitioner, and receiver information.

However, when the amount of data increases, the points on the map multiply; it gets harder to understand the context and main idea of the map. To avoid misunderstanding, the project will restrict itself to a quarter of the complaints register (no. 1) until a better data structure and format are developed in the project.

---

## Part 2. Web Portal and Automated Data Pipeline

### System Architecture & Hardware Transition Justification

The project transitioned from a traditional desktop GIS workflow in ArcGIS Pro to a standalone data-driven web research portal primarily due to hardware constraints. The primary research device, a **MacBook (M2)**, cannot natively run ArcGIS Pro because the software relies exclusively on Microsoft Windows operating environments and x86 system architecture. Rather than relying on resource-intensive virtual machines or manual code updates inside static HTML files, the project was re-engineered into an open-access web research portal: data records are typed directly into a spreadsheet, and the website, interactive map, and analytical charts rebuild themselves automatically.

In the initial web version, every record sat inside the JavaScript of the dashboard. Adding one decree meant editing code line by line, which cannot work for a register of 860 decrees. The new design separates the data from the website. The work is described below in five steps:

1. **Data layer:** one place to enter data (CSV files, an Excel workbook, or a Google Sheet).
2. **Python pipeline:** a script that reads, cleans and checks the data and writes one JSON file.
3. **Flask server:** a small program that serves the site and refreshes the JSON when the data changes.
4. **Front end:** the HTML, CSS and JavaScript that draw the map, charts, filters and tables from that JSON.
5. **Publishing:** a GitHub repository that rebuilds the data on a schedule and hosts the site.

### First Outcomes, Updated: Seven Linked Tables

The first version had three tables. The database now has seven, all linked by the foreign key `decree_id`. The original three still hold the archival record; the four new ones hold the analysis. Counts below are the rows the portal uses after cleaning (blank spreadsheet rows removed).

| Table | Rows | What it records | Own key |
| ------ | ------ | ------ | ------ |
| petitioners | 53 | Petitioner name, title, gender (male / female / group), complaint subject, month, year | decree_id |
| locations | 75 | Modern place, Ottoman receiver place, latitude and longitude (one decree can have several places) | location_id |
| receivers | 100 | Officials who received the decree (Kadi, Pasha, Vizier, ...) | receiver_id |
| defendants | 52 | The accused party, its category and status | defendant_id |
| financial_claims | 52 | Sums in guruş and akçe, with a normalized value (1 guruş = 80 akçe) | claim_id |
| admin_hierarchy | 53 | Eyalet, sancak, kaza and village of each decree | hier_id |
| resolutions | 52 | Type and summary of the imperial directive | resolution_id |

The tables hold decrees 1 to 57 of Register no. 1 (53 petitioner rows, since some numbers are not in the dataset). Decree 57 does not yet have rows in `defendants`, `financial_claims` and `resolutions`; the portal shows placeholders for it until they are entered.

### Step 1. Data Layer: One Place to Enter Data

The only thing I edit now is a table. A setting file, `config.json`, tells the project which of three sources to read, so the same website works with any of them.

| Source | "source" value | Where the data lives | When the site updates |
| ------ | ------ | ------ | ------ |
| CSV files | csv | Seven files in `data/source/`, one per table | Right after I save a file (local server) |
| Excel | excel | `data/source/portal_data.xlsx`, seven sheets | Right after I save the workbook (local server) |
| Google Sheets | google_sheets | A Google Sheet with seven tabs, shared as "anyone with the link can view" | Within five minutes, or at once with a refresh link |

Three rules keep the tables consistent:
* **One decree, one row per table.** A new decree gets a row in each of the seven tables with the same `decree_id`. `locations` and `receivers` may have several rows per decree.
* **IDs are automatic.** I leave `location_id`, `receiver_id`, `claim_id` and the other ID columns empty; the pipeline numbers them.
* **Column names never change.** The workbook has the same headers as the CSV files, and `petitioner_gender` has a drop-down (male, female, group) to prevent spelling variants.

The workbook is generated from the CSV files by one command, so the three sources always start from identical data.

### Step 2. Python Pipeline: From Spreadsheet to One JSON File

Four scripts in the `scripts/` folder do the data work, using the `pandas` library.

| Script | Role | Status |
| ------ | ------ | ------ |
| `export_data.py` | Reads the chosen source, cleans and checks it, writes `data/processed/dashboard_data.json` | Rewritten |
| `make_excel_template.py` | Builds `portal_data.xlsx` (seven sheets, styled headers, gender drop-down) from the CSV files | New |
| `analyze.py` | Joins `petitioners`, `locations` and `receivers`; writes the GIS master CSV for ArcGIS Pro, the SQLite database and three charts | Unchanged (three tables) |
| `export_excel.py` | Saves each CSV as a separate Excel file | Unchanged |

`export_data.py` is the heart of the system. It works in six stages:
1. **Read** the tables from CSV, Excel or the Google Sheet, as plain text so that nothing is silently converted.
2. **Check the columns.** If a required column is missing, it stops and names the table and column.
3. **Clean.** It trims spaces, treats null as empty, removes blank spreadsheet rows, turns 1.0 into 1, and gives a new number to any empty ID.
4. **Apply project rules.** `woman` becomes `female`; `normalized_gurus` is calculated as `guruş + akçe / 80` when empty; the year 1059 becomes a number while 1058 / 1059 stays text; map points with missing or impossible coordinates are left off the map.
5. **Validate.** It warns about duplicate IDs, a `decree_id` that has no petitioner, and decrees that lack a row in a table. A strict mode turns warnings into a failure.
6. **Write** the JSON to a temporary file and then replace the old one, so the website never reads a half-written file.

The Google Sheets reader downloads each tab as CSV through Google's public export address. It gives a clear message if the ID is wrong or the sheet is not shared. `analyze.py` still reads only the original three tables; extending it to all seven is a planned step.

### Step 3. Flask Server: Keeping the Site Up to Date

`app.py` is a small Flask program that serves the web page and the data. In the first version it only sent a static JSON file. Now it also checks whether the data has changed before each request.

* **CSV or Excel source:** if a source file is newer than the JSON, the server rebuilds the JSON before answering.
* **Google Sheets source:** the JSON is rebuilt when it is older than `refresh_seconds` (five minutes by default).
* **Failure is safe.** If the sheet cannot be reached or a file is broken, the server keeps sending the last good JSON and records the error, so the public page does not break.

Two helper addresses support the work:

| Address | Purpose |
| ------ | ------ |
| `/api/refresh` | Forces an immediate rebuild after I edit the data |
| `/api/status` | Shows the row count of each table, validation warnings, the last sync time and the last error |

The server runs locally with `python app.py` and opens at `http://127.0.0.1:5000`.

### Step 4. Front End: How the Page Draws Itself

The browser side has three files. None of them contains research data any more; they only describe how to display whatever the JSON holds.

#### index.html: the page structure
It is a skeleton with empty containers that JavaScript fills. From top to bottom:
* **Title band** with buttons for language (English / Türkçe), light or dark mode, and CSV export, plus three view tabs.
* **Four KPI cards:** total decrees, total claimed guruş, most frequently accused category, and active locations.
* **Filter panel:** free-text search, complaint type, defendant status, eyalet, and a guruş range.
* **Three views:** (1) the map with the decree register and a dossier of the selected decree, (2) four analytic charts, (3) an explorer for the seven tables.

The page loads four open libraries: Leaflet (maps), Chart.js (charts), topojson-client (country borders) and Lucide (icons).

#### static/dashboard.css: the look
The design is called "Charter": navy and brass on a cream background, with a matching dark mode. Colors and sizes are stored as variables at the top of the file, so a change there restyles the whole site. The layout adapts at two widths (1120 px and 640 px), buttons are at least 44 px tall, keyboard focus is clearly outlined, and animations switch off for readers who ask their system to reduce motion.

#### static/dashboard.js: the behavior
The script is organized in 16 numbered sections:

| Section | What it does |
| ------ | ------ |
| 1, 3 | Holds the seven tables and joins them by `decree_id` into one record per decree (`buildMasterDecrees`); sorts complaints into seven standard categories |
| 4, 5 | English and Turkish dictionary for every label; application state (language, theme, filters, selected decree) |
| 6, 7 | Reads colors from the stylesheet; draws the density heatmap on a canvas without any extra plug-in |
| 8 | Builds the map with country borders; fills the filter menus and the legend from the data |
| 9 | Applies filters and recalculates the KPI cards |
| 10 | Draws one marker per location, with a popup; toggles the heatmap; fits the map to the filtered points |
| 11 | Decree register (list) and the dossier of the selected decree |
| 12 | Four Chart.js charts, each with a table version of the same numbers |
| 13 | Seven-table explorer and its CSV export |
| 14, 15 | Switching views, theme and language; exporting filtered results; remembering the user's settings |
| 16 | Start-up: loads the JSON, then builds the filters, map, charts and tables |

Because every menu option, marker, chart bar and table row is computed from the loaded data, a new decree or a new eyalet in the spreadsheet appears in the filters, on the map and in all charts without touching these files.

#### What I changed in this update
1. Removed all embedded data rows from `dashboard.js` and replaced the seven hard-coded tables with empty ones that are filled from the JSON.
2. Moved the joining step into a function (`buildMasterDecrees`) that runs after the data arrives. Before, it ran too early, so the downloaded data never reached the screen.
3. Made the page request the JSON without browser caching, so a fresh edit shows on the next reload.

The map, charts and tables are accessible without sight of the map: the register and an expandable text table list every location, and each chart has a data table. Filter and selection changes are announced to screen readers. This has not been checked with a screen-reader user yet.

### Step 5. Publishing and Automation: GitHub

The project lives in a public GitHub repository, [themanjisrt/Hist_GIS_2](https://github.com/themanjisrt/Hist_GIS_2). Everything described above is in it: the data, the scripts, the web files, and one automation file.

* **Version history.** Every change to the data or code is saved with a date, so earlier states of the dataset can be recovered and cited.
* **Scheduled sync.** `.github/workflows/sync-data.yml` is a GitHub Actions workflow. It runs `export_data.py` every hour, whenever a file in `data/source/` or `config.json` changes, and on demand, and then saves the new JSON in the repository.
* **Source setting.** `config.json` currently points to the Google Sheet, so the hourly run pulls the latest spreadsheet rows.
* **Static hosting.** The page only needs the HTML, CSS, JavaScript and JSON files, so it can also be published as a static site with GitHub Pages, where it reads the same JSON.

The flow is therefore: I edit the Google Sheet, the workflow refreshes `dashboard_data.json`, and the website shows the new records without any change to the code. The Flask server is used on my own computer for testing; the hosted site does not run Python.

Because the Sheet is readable by anyone with its link, the data in it is public. That fits a project whose final goal is an open-access dataset.

### Data Quality: What the New Pipeline Found and Fixed

Moving the data out of the code exposed eight problems in the earlier version. They are corrected in the pipeline, so they do not return when new data is added.

| Problem found | Effect | Correction |
| ------ | ------ | ------ |
| Four tables were typed into the JavaScript | New data needed code edits | Moved to CSV files / Google Sheet tabs |
| The page joined its tables before the JSON arrived | Data loaded from the JSON never reached the screen | Join moved into `buildMasterDecrees`, run after loading |
| Decree 57 missing on the page | 52 decrees shown instead of 53 | The page now shows all rows in the data |
| `woman` and `female` used for the same group | The gender chart counted Ayşe Hatun as male | Normalized to `female` during sync |
| Blank spreadsheet rows (2 in locations, 6 in receivers) | Empty records and empty map points | Removed during cleaning |
| `decree_id` written as 1.0 | Inconsistent keys | Converted to whole numbers |
| Years exported as 1059.0 | Wrong display in the dossier and CSV export | Year kept as an integer; 1058 / 1059 stays text |
| Decree 57 has no defendant, claim or resolution rows | Placeholders on the page | A warning lists it at every sync until the rows are entered |

The warnings are the project's data-quality log: each sync reports duplicate IDs, decrees without a petitioner, and decrees missing from any table. A test decree (58) in the Google Sheet currently triggers such a warning.

### Adding a New Decree, Limitations, and Next Steps

Adding a decree now takes six steps and no code:
1. Open the Google Sheet (or the CSV or Excel file).
2. Add one row to `petitioners` with the next `decree_id`.
3. Add rows with the same `decree_id` to `locations` (with latitude and longitude) and `receivers`.
4. Add one row each to `defendants`, `financial_claims`, `admin_hierarchy` and `resolutions`. Leave the ID columns empty.
5. Wait for the hourly sync, or run `export_data.py` (or open `/api/refresh` on the local server) to see the result at once.
6. Read the sync warnings and correct anything they list.

**Limitations.** The register has 860 decrees, but the dataset currently covers decrees 1 to 57, in line with the plan to start with about a quarter of the register. The ArcGIS Pro project file (`.aprx`) has not been created yet; the GIS master CSV is ready for it. `analyze.py` still uses three tables. Map and chart rendering and screen-reader use still need a check on the published site.

**Next steps.**
* Enter the missing rows for decree 57 and complete or delete the test decree 58.
* Extend `analyze.py` and the GIS master file to all seven tables.
* Build the ArcGIS Pro map (XY Table To Point, symbolized by complaint subject) and add its density maps to this story.
* Publish the dataset as an open-access file with the final version of the site.

---

### Sources
* Primary source: Presidency of State Archives (Devlet Arşivleri Başkanlığı), *1 Numaralı Şikâyet Defteri* (H. 1059 / 1649–1650 CE).
* Place names: *Kaynaklarıyla Osmanlı Coğrafyası Yer Adları Sözlüğü* (Dictionary of Ottoman Geographical Place Names with Sources).
* Comparative projects: Mapping Ottoman Epirus (MapOE); The 1832/33 Ottoman Property Survey of Cyprus.
* Boundary data in the web portal: Natural Earth (public domain).
