NFL Data Extractor
Overview
This Python script utilizes the nfl_data_py library to automate the extraction, cleaning, and local storage of comprehensive NFL datasets. It pulls down a wide variety of metrics—ranging from standard play-by-play and seasonal data to advanced Next Gen Stats (NGS) and Pro Football Reference (PFR) metrics—and exports them as clean, analysis-ready CSV files.

Estimated Setup Time: < 5 minutes

Prerequisites
Before running the script, ensure you have Python installed along with the required libraries. You can install the dependencies via pip:

Bash
pip install nfl_data_py pandas
Quick Start Guide
To get this script running, you only need to modify two variables. Follow these prioritized steps:

Set your output directory: Open the script and locate Line 9. Replace Your directory here with the absolute or relative path where you want the CSV files saved.

Example: output_dir = "./nfl_2024_data/"

Set your target year(s): Locate Line 21. Change the years list to the specific season(s) you want to pull data for.

Example: years = [2023, 2024]

Run the script: Execute the script in your terminal or IDE.

Bash
python nfl_data_extractor.py
Note: Depending on your internet connection and the number of years selected, the script may take several minutes to run due to the massive volume of data being downloaded.

Data Exported
Once the script completes, your output directory will be populated with the following categories of CSV files:

Core Matchup Data: Play-by-play (pbp_data), weekly, and seasonal data (broken down by ALL, REG, and POST season).

Roster & Draft Info: Weekly/seasonal rosters, draft picks, draft pick values, and combine data.

Advanced Analytics: * Next Gen Stats (NGS): Passing, rushing, and receiving metrics.

Pro Football Reference (PFR): Advanced seasonal and weekly metrics.

Quarterback Ratings: QBR data for both NFL and College levels (weekly and seasonal).

Ancillary Data: Win totals, snap counts, depth charts, injury reports, schedules, betting lines (sc_lines), official/referee data, and FTN charting data.

Notes & Troubleshooting
SSL Context: The script includes a workaround (ssl._create_default_https_context = ssl._create_stdlib_context) to bypass common SSL certificate verification errors that sometimes occur when pulling data via pandas/urllib on certain OS environments.

Missing Years: Some datasets (like draft_values.csv and team_desc.csv) are static or historical and do not require a year parameter; they will pull the most up-to-date baseline data available.
