# Welcome to the CuratedModelGut wiki!



## Instructions for curation within the CuratedModelGut project

### Step 1: Identify a study you would like to curate
Open the file “[List_of_papers_for_curation](https://docs.google.com/spreadsheets/u/0/d/1O-vL8cEWG7wqczvfSu_TvxphKw3ofBj88CxGM10-hhc/edit)” and scroll to the right. There is a column called “Primary curator”, where you can put your name to identify that you will curate this study. If there is already a name, then someone else will curate it. Under the  ‘Status of curation’ column, change the drop down option to ‘Under curation’, indicating that you are working on the study.

The columns ‘Metagenomics’, ‘Proteomics’,’Metabolomics’, and ‘Transcriptomics’ identify which datasets we believe the study contains. This allows you to identify studies that match your areas of expertise, or that you are interested in.

 Using the studies DOI (also present in the file, in the same row) you should access the manuscript for the study. If the study is not open access, write under the ‘Comments’ column of the “[List_of_papers_for_curation](https://docs.google.com/spreadsheets/u/0/d/1O-vL8cEWG7wqczvfSu_TvxphKw3ofBj88CxGM10-hhc/edit)” file “Not open access” and move onto another study.

Once you have assigned a study to yourself you can begin curating the metadata.


### Step 2: Curation of the metadata
Copy the ‘[TEMPLATE-sample_metadata.xlsx](https://drive.google.com/open?id=17DSQnWS559pUiNKW-QKPvzj7NfExFW8N&usp=drive_copy)’ file into the folder called “Curated_Studies” and rename it with the naming style described below. Note: Please make sure you copy the template and dont move it, as then others can not find it.
Studies are named according to the following style: the last name of the first author of the work, the first author's first name initial (capitalised), an underscore, and then the year of the work
Example: For the study below the metadata file would be called ‘ColosimoR_2024.xlsx’’ because the first authors name is Raffaele Colosimo so ColosimoR, then underscore, and finally it was published in 2024. If there is already a study with the same name (i.e. the author published two papers in the same year) then add a letter to the end of the name, such as ColosimoR_2024a.


Identify what types of data should be available for the study by searching for it in the following excel: https://docs.google.com/spreadsheets/d/1GKaAtc2EK-ZkiBlmvEyeHKAGxrGZYo6863mD3sG0AQw/edit?usp=drive_link 
Now you know which data should be available, look through the paper to identify where the data is, and what metadata is available. Use this information to fill in the study specific metadata sheet. 
Take detailed notes when you encounter a confusion  or when uncertainty arises during the metadata cleaning, as this will help guide the group discussion. You can collect these notes and discussion points in a separate file.

### Step 3: Confirming curation
Now you have curated the paper, open the  “[List_of_papers_for_curation](https://docs.google.com/spreadsheets/u/0/d/1O-vL8cEWG7wqczvfSu_TvxphKw3ofBj88CxGM10-hhc/edit)” file and in the ‘Status of curation’ column, change the drop down option from ‘Under curation’ to ‘Primary curation complete’.
Once completed, move onto the next paper. Note: Each study's metadata should be stored in a separate metadata sheet.

### Step 4: Secondary curation
Once a study was been curated, a second researcher needs to validate the curation, confirming they agree with the data. To do this, go to the “[List_of_papers_for_curation](https://docs.google.com/spreadsheets/u/0/d/1O-vL8cEWG7wqczvfSu_TvxphKw3ofBj88CxGM10-hhc/edit)” file and find a study you would like to validate. Then look under the ‘Secondary data curator’ column and if it is empty, add your name. 
Go to the ‘Curated_Studies’ folder and search for the study metadata file. 
Look over, but do not edit, the study file and assess if all fields are filled in correctly, checking against the original paper when needed.
If you notice issues, write them in the ‘Comments’ column in the “[List_of_papers_for_curation](https://docs.google.com/spreadsheets/u/0/d/1O-vL8cEWG7wqczvfSu_TvxphKw3ofBj88CxGM10-hhc/edit)” file.
In the next meeting we can discuss the comments, and once a consensus is made, change the ‘Status of curation’ columns drop down option to ‘Secondary curation complete’.


If you have noticed an issue with a paper, please note it under ‘Notes for further discussion’ and it will be discussed in the next monthly meeting. Once a decision is made it will be put under ‘Lessons learnt from experience’.


### Lessons learnt from experience:
Proteomics data, such as in MASSIVE, will often be locked behind a password which is provided in the data availability statement.
Remember to write the name of the study name given for the curation file in the ‘List_of_papers_for_curation’ incase there is another study from the same authors in future.



## FAQ

**The study has a range of values for pH, what do I add into the list?**
Provide the mean value of the range.

**The data is on MG-RAST, do I include it?**
MG-RAST is no longer maintained so we do not include it as FAIR. Based on this, if there is no other source, ignore the data as we cannot ensure access.

**Does your study use a standard in-vitro method but alter the protocol somehow i.e. media or timings?**
Include this information in the ‘additional_information’ column in the metadata sheet.

**Does your study have metabolomic data, but no datasheet provided?**
Count that as ‘N’ for not present, as we cannot include the data anywhere.

**My sample has multiple run accessions what do I do?**
Ignore that sample, and if all samples have this issue, move to another study as we require paired data for the analysis of samples.

**When does the time counting begin? Does it include the stabilisation period (if mentioned)?**
Yes, we calculate the samples timepoint based on including the stabilisation period.

**What counts as ‘pooled’ donor material?**
If the sample comes from multiple donations from a single donor, or multiple donors samples combined, both count as pooled for the purposes of this project due to the variability of the microbiota within a patient, and the commonly lacking timescale information on these donations.

**I have biosample IDs / experiment accessions, do I need to get the run accession for the samples? **
Yes, we need the data to be standardised, but to help we have created a website which converts the accessions for you to make it easier; https://thh32.github.io/Experiment-to-Run/
