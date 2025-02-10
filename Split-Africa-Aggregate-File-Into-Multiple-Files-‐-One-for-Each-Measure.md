```python
"""
Usage:
------
This script processes an Africa aggregate data file (e.g., combined-<disease_name>-africa-lvl-agg.csv)
and splits it into multiple files based on unique measures found in the data. Each measure is written
to its own CSV file.

Example Input File:
--------------------
combined-oncho-africa-lvl-agg.csv (Partial Example):
scenario,measure,year_id,mean
scenario_1,processed_prevalence,2000,0.339287
scenario_1,prob_all_ius_under_threshold,2000,0
scenario_1,processed_prevalence,2001,0.320475
...

Output:
-------
For each measure in the input file, a new CSV file will be created with the pivoted data.
The files are saved in the same directory as the input file.

Example Usage:
--------------
Run the script by providing the path to the Africa aggregate file as an argument:

$ python split_africa_aggregate_data.py "path/to/combined-oncho-africa-lvl-agg.csv"

This will generate files like:
- combined-oncho-africa-lvl-agg_processed_prevalence.csv
- combined-oncho-africa-lvl-agg_prob_all_ius_under_threshold.csv

"""

import argparse
import sys
from pathlib import Path

import pandas as pd

from endgame_postprocessing.post_processing import canonical_columns

parser = argparse.ArgumentParser(
    description="Split Africa aggregate data file into one file per measure."
)
parser.add_argument(
    "path",
    type=str,
    help="Path to Africa aggregate file (combined-<disease_name>-africa-lvl-agg.csv)",
)
args = parser.parse_args()

path_to_africa_aggregate_file = args.path


africa_aggregate_df = pd.read_csv(
    path_to_africa_aggregate_file,
    usecols=[
        canonical_columns.YEAR_ID,
        canonical_columns.SCENARIO,
        canonical_columns.MEASURE,
        "mean",
    ],
)

print("Loaded Africa aggregate file successfully.", file=sys.stderr)

# Extract the names of the measures
measures = africa_aggregate_df[canonical_columns.MEASURE].unique()
print(f"Found {len(measures)} unique measures: {measures}.", file=sys.stderr)

for measure in measures:
    print(f"Processing measure: {measure}...", file=sys.stderr)

    # Filter the DataFrame for the current measure
    selection_mask = africa_aggregate_df[canonical_columns.MEASURE] == measure

    # Select the data corresponding to the measure from the column
    filtered_data = africa_aggregate_df[selection_mask]

    # Pivot the DataFrame
    pivoted_data = filtered_data.pivot(
        index=canonical_columns.YEAR_ID, columns=canonical_columns.SCENARIO, values="mean"
    ).reset_index()

    # Write the pivoted dataframe to a file named after the input file but with the measure name appended
    output_file_name = Path(path_to_africa_aggregate_file).stem + f"_{measure}.csv"
    output_file_path = Path(path_to_africa_aggregate_file).parent / output_file_name
    pivoted_data.to_csv(output_file_path, index=False)

    print(f"Written measure {measure} to file: {output_file_name}", file=sys.stderr)

print(
    "Processing complete. All measures have been written to their respective files.",
    file=sys.stderr,
)
```