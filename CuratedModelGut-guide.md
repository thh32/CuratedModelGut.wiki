# Welcome to the CuratedModelGut wiki!



## Instructions for curation within the CuratedModelGut project

### Step 1: Identify a study you would like to curate
Open the file “[List_of_papers_for_curation](https://docs.google.com/spreadsheets/u/0/d/1O-vL8cEWG7wqczvfSu_TvxphKw3ofBj88CxGM10-hhc/edit)” and scroll to the right. There is a column called “Primary curator”, where you can put your name to identify that you will curate this study. If there is already a name, then someone else will curate it. Under the  ‘Status of curation’ column, change the drop down option to ‘Under curation’, indicating that you are working on the study.

The columns ‘Metagenomics’, ‘Proteomics’,’Metabolomics’, and ‘Transcriptomics’ identify which datasets we believe the study contains. This allows you to identify studies that match your areas of expertise, or that you are interested in.

 Using the studies DOI (also present in the file, in the same row) you should access the manuscript for the study. If the study is not open access, write under the ‘Comments’ column of the “[List_of_papers_for_curation](https://docs.google.com/spreadsheets/u/0/d/1O-vL8cEWG7wqczvfSu_TvxphKw3ofBj88CxGM10-hhc/edit)” file “Not open access” and move onto another study.

Once you have assigned a study to yourself you can begin curating the metadata.

[Download Excel file](https://drive.google.com/uc?export=download&id=FILE_ID)

### Step 2: Curation of the metadata
Download the ‘[sample_metadata.xlsx](https://drive.google.com/uc?export=download&id=17DSQnWS559pUiNKW-QKPvzj7NfExFW8N)’ file and rename it with the naming style described below. 

### Naming of files
Studies are named according to the following style: the last name of the first author of the work, the first author's first name initial (capitalised), an underscore, and then the year of the work.

_**Example:** For the study below the metadata file would be called ‘ColosimoR_2024.xlsx’’ because the first authors name is Raffaele Colosimo so ColosimoR, then underscore, and finally it was published in 2024. If there is already a study with the same name (i.e. the author published two papers in the same year) then add a letter to the end of the name, such as ColosimoR_2024a._


Identify what types of data should be available for the study by searching for it in the [List_of_papers_for_curation](https://docs.google.com/spreadsheets/u/0/d/1O-vL8cEWG7wqczvfSu_TvxphKw3ofBj88CxGM10-hhc/edit)
Now you know which data should be available, look through the paper to identify where the data is, and what metadata is available. Use this information to fill in the study specific metadata sheet. The excel has been designed to use dropdown menus for many options, please use these as these are the validated options for the standardisation process.

_**Tip:** Take notes when you encounter when uncertainty arises during the metadata cleaning, then create an issue on the GitHub so we can discuss and add the resolved decision to the FAQ for future contributors._

### Step 3: Confirming curation
Now you have curated the paper, open the  “[List_of_papers_for_curation](https://docs.google.com/spreadsheets/u/0/d/1O-vL8cEWG7wqczvfSu_TvxphKw3ofBj88CxGM10-hhc/edit)” file and in the ‘Status of curation’ column, change the drop down option from ‘Under curation’ to ‘Primary curation complete’.

_**Note:** Each study's metadata should be stored in a separate metadata sheet._

### Step 4: Secondary curation
Once a study was been curated, a second researcher needs to validate the curation, confirming they agree with the data. To do this, go to the “[List_of_papers_for_curation](https://docs.google.com/spreadsheets/u/0/d/1O-vL8cEWG7wqczvfSu_TvxphKw3ofBj88CxGM10-hhc/edit)” file and find a study you would like to validate. Then look under the ‘Secondary data curator’ column and if it is empty, add your name. 
Go to the ‘Curated_Studies’ folder and search for the study metadata file. 
In the file add a new sheet called 'Reviewer II' and make a list of your proposed edits here. , but do not edit, the study file and assess if all fields are filled in correctly, checking against the original paper when needed.
If you notice issues, write them in the ‘Comments’ column in the “[List_of_papers_for_curation](https://docs.google.com/spreadsheets/u/0/d/1O-vL8cEWG7wqczvfSu_TvxphKw3ofBj88CxGM10-hhc/edit)” file.
In the next meeting we can discuss the comments, and once a consensus is made, change the ‘Status of curation’ columns drop down option to ‘Secondary curation complete’.


## Continued development
If you have noticed an issue with a paper, please create an issue and we will go over all outstanding issues in the next monthly meeting. Once a decision is made it will be put under ‘Lessons learnt from experience’ or the FAQ.


### Lessons learnt from experience:
Proteomics data, such as in MASSIVE, will often be locked behind a password which is provided in the data availability statement.
Remember to write the name of the study name given for the curation file in the ‘List_of_papers_for_curation’ incase there is another study from the same authors in future.


