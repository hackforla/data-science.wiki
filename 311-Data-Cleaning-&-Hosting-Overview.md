### 311 Data Cleaning & Hosting Project Summary

****Background**** 

The 311 service request dataset is very large and challenging to host or query in in-browser environments. To make this data more accessible and usable, the project aims to process, clean, and split it into manageable files, enabling users to work with the data efficiently. 

**Tools Used** 
- Python & Jupyter Notebook – for data cleaning and transformation 
- Pandas – for processing large datasets efficiently 
- Colab – for providing user access to temporary dataset files 

**Objective** 
Build a reproducible pipeline that: 
- Downloads raw 311 Service Request data. 
- Cleans the dataset according to standardized rules for consistency and quality. 
- Splits the data by year, then by month, with each file around 100MB in size. 
- Provides cleaned and split datasets via Colab for direct download by users (instead of publishing the datasets to GitHub as an append-only warehouse). 

**Process** 
**1. Data Acquisition** 
- Downloaded 311 Service Request data from the city’s open data portal. 
- Stored raw files to ensure reproducibility. 

**2. Data Cleaning** 
Data cleaning was essential to prepare the 311 service request data for analysis. The following high-level steps were performed:
- Removing duplicates: Eliminated duplicate rows to prevent biased results.
- Handling missing values: Identified missing data and addressed critical gaps, including filling or dropping values based on context.
- Converting date columns: Standardized all date fields to proper datetime format to support time-based analysis.
- Analyzing categorical variables: Reviewed key categorical fields to identify redundancies and simplify the dataset.
- Dropping unnecessary columns: Removed irrelevant or unique identifier columns to improve processing efficiency.
- Standardizing categorical data: Converted text columns to lowercase for consistency and to reduce errors in analysis.
- Cleaning geographical data: Addressed missing or invalid entries in location-related fields such as ZipCode to ensure accurate analysis.
- Saving cleaned data: Partitioned and saved the cleaned dataset into monthly files for easier time-series analysis and handling of large datasets.

**3. Data Splitting** 
- Partitioned cleaned datasets by year, then by month. 
- Organized files in a clear folder hierarchy for easy access. 

**4. Jupyter Notebook/ Colab Notebook** 

- Created a documented notebook to: 
   - Download raw data 
   - Apply cleaning rules 
   - Automate splitting logic 
   - Save outputs in the required folder structure 

Notebook includes detailed notes explaining the purpose of each cleaning step. 

**Deliverables** 
- Annotated Jupyter Notebook with the full data pipeline 
   - Github [https://github.com/hackforla/data-science/tree/177-create-311-data-csv-files-that-can-be-accessed-through-a-jupyter-notebook/311-data/CSV_files](https://github.com/hackforla/data-science/tree/177-create-311-data-csv-files-that-can-be-accessed-through-a-jupyter-notebook/311-data/CSV_files)
   - Colab-  [ https://colab.research.google.com/drive/1_HFqnSOIDqDCtF3jmslmzkZ82eho10lY?usp=sharing
](https://colab.research.google.com/drive/1_HFqnSOIDqDCtF3jmslmzkZ82eho10lY?usp=sharing)
- Cleaned and partitioned datasets available as runtime temporary files on Colab 
- Documentation of cleaning rules: [ https://github.com/hackforla/data-science/blob/main/311-data/CSV_files/Docs/CleaningRules.txt]( https://github.com/hackforla/data-science/blob/main/311-data/CSV_files/Docs/CleaningRules.txt)
 