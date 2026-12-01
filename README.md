## LLM Jaccard Index - Workflow and Division of Tasks (Codes in Jaccard_Codes)

### 1. Entity Extraction

The project author ran a Python script that submitted each description to an LLM through the University of Vienna Academic AI API.

The extraction model was configured as `gpt-5.5`.

The prompt excluded geographic entities such as cities, countries, neighborhoods, and streets, while retaining people, organizations, institutions, brands, and named venues. Repeated mentions were retained for frequency counting.

The script aggregated the results into CSV tables and cached completed requests so interrupted runs could resume. The Jaccard Statistics then were computed with the given `JaccardIndex_BaseCode`.

### 2. Entity Normalization — Performed by GPT-5.5

Perplexity reviewed the named-entity table for spelling variants, abbreviations, translations, and different names referring to the same entity.

Selected ambiguous candidates were researched through web searches. Where an entity could not be identified with certainty, the most likely interpretation was applied and documented as an assumption.

The normalization and aggregation were applied using Python. Rows were merged only when `model`, `configuration`, `perspective`, and the normalized entity name matched. Counts were added separately for each repetition. Find the exact process in the documentation csv's (CSV's Jaccard)

### 3. CSV Files

| File / Table | Contents |
|---|---|
| Entity frequency tables | One row per entity, model, configuration, and perspective, with mention counts in `iteration_1`–`iteration_5`. |
| Applied normalization mapping | Original names, normalized names, the basis for each change, and the number of affected rows. |
| Complete normalization mapping | All original names, including unchanged entries. |
| `pe_jaccard_mean.csv` | Precomputed mean Jaccard similarities for place entities. |
| `ne_jaccard_mean.csv` | Precomputed mean Jaccard similarities for named entities. |
| `merged_means.csv` | The two sets of mean values matched by model, configuration, and perspective. |

The column `place_name` is retained in both entity frequency tables, including the named-entity table.

### 4. Visualization

Perplexity provided the Python code for matching the two mean-value tables and creating the charts. The project author executed the code locally.

The script:

- Standardizes model names and configuration labels.
- Matches existing means by model, configuration, and perspective.
- Checks for duplicate keys and unmatched rows.
- Creates grouped bar charts comparing places and named entities.
- Exports individual PNG charts, a combined PDF, and the matched CSV table.

## Human Data - Text Jaccard Index

### 1. Entity Extraction

The Texts were uploaded to the U:AI Chatbot (gpt-5.5), which than following the prompts "Find all place entities and give them back in csv format" & "find all named entities, exclude geographic entities such as cities, countries, neighborhoods, and streets, while retaining people, organizations, institutions, brands, and named venues." generated two lists (One for places, one for names) for each Text. 

Afterwards the lists were normalized by the same chatbot.
