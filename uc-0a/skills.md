# skills.md

skills:
  - name: classify_complaint
    description: Classifies a single complaint string into a category, priority, and reason based on enforcement rules.
    input: string (complaint description)
    output: dictionary {category, priority, reason, flag}
    error_handling: If input is empty or null, return category 'Other' and flag 'NEEDS_REVIEW'.

  - name: batch_classify
    description: Reads an input CSV file, iterates through rows to apply classify_complaint, and writes the results to an output CSV.
    input: CSV file path
    output: CSV file containing original data plus classification columns
    error_handling: Logs rows that fail classification and continues processing the remaining rows.
