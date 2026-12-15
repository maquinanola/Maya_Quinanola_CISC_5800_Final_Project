# Data acquisition

1. Open [SAMHSA TEDS-D 2023](https://www.samhsa.gov/data/data-we-collect/teds-treatment-episode-data-set/datafiles/teds-d-2023) and choose **Delimited**.
2. Extract the ZIP. Place **tedsd_puf_2023.csv** here for local execution, or upload it directly to a Colab session.
3. Check for 1,474,025 records and 76 columns. The code loads nine columns and retains 952,358 episodes with REASON 1 or 2.

The original file has SHA-256 checksum 8073f862775c60e538ff0a607bd521339d1eca9189e1f454f60ef3948f9faf63. The raw data stay outside version control. See the [2023 codebook](https://www.samhsa.gov/data/system/files/media-puf-file/teds-d-2023-ds0001-info-codebook_v1.pdf) for mappings, coverage and disclosure controls.
