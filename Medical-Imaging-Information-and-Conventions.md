# Adding Imaging to the OMOP CDM

If you are just beginning, we strongly recommend that you read the Book of OHDSI chapter on Medical Imaging first.  ADD LINK.

## Decision tree - Getting started
<img width="900" height="400" alt="MI-CDM Convention - Page 1" src="https://github.com/user-attachments/assets/cf2b77bc-3ca2-4eea-b451-b9ca8e354673"/>

-----------------
## Step XX:  Installing OMOP

Reference something else.

## Step XX:  Add Medical Imaging extension tables

### GitHub

### DDL, DML 

## Step XX: Add DICOM vocabulary as OMOP concepts

Standard concepts v. custom concepts - where are we now regarding vocab integration?


## Step XX: Determining High value DICOM Attributes

Each modality in DICOM has a separate "Instance Object Definition" or IOD.  For example, "CT IOD".  Each modality then has different DICOM attributes defined.  Additionally, DICOM attributes are defined at the Study, Series or Instance level.  Although most high value DICOM attributes are defined at the study and series level, there may be some which are defined at the instance level.

Add Kyulee's list here 


## Step XX: DICOM Image ETL (Attributes) Conventions  

### Private Tags 

### Accession number linking 


## Step XX: Methods to harvest DICOM Image Attributes

### Extracting the header data and ingesting into the measurements table 

### Indexing a DICOM archive for the ETL 

### Data Quality tests they can run to assess their goal 


### How would keep current  

### Performance throttling needed for migration off of Production PACS systems.  Throughput concerns on the overall system. 


## Step XX: Image Feature and Results ETL Conventions  

### Linking imaging features and results from radiology reports

#### Compare image derived features to interpretation from imaging specialists 

#### Note the model similarity to the note/Note_NLP model used for NLP/LLM work. 

### The pipeline for taking imaging, apply algorithms, and generating imaging features with provenance 

### Version control of the algorithm used 

### How to generate concepts for radionomic features 

### Where is the feature location coding with a concept 

### Granularity 

### How do we link features together into imaging findings 

### Aka a finding is a nodule which has many features 

### How do we link imaging findings over time or across imaging modalities 

#### Episode and episode events tables 

### Vocabulary issues around imaging findings (e;g., RadLex)
