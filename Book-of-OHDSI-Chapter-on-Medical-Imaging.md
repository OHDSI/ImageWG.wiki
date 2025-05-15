# Book of OHDSI Chapter on Medical Imaging 

## Why is imaging research important to combine with EHR research 

## Goals of integrated imaging into OMOP 

### Provenance of imaging derived features 

### Vision for federated learning with imaging data we can accomplish 

### Scalability 

## What is DICOM  

### The DICOM Standard 

### What is a UID 

### What is PACS, VNA, Modality

### Metadata vs image derived features 

### Acquisition parameters (How the images were generated) 

### Image derived feature (Features that describe what is in the image) 

## How is imaging typically integrated into clinical workflow 

### MRN, Imaging order, Accession Number, the Reporting 

### Person Table, Procedure Table 

## What are the challenges of working with imaging data for research 

### Variability of imaging protocoling 

### Study and Series naming conventions (or lack thereof) 

### Binary Data 

### File Size 

### DICOM De-identification 

#### Metadata 

#### Burned in identifiers in pixel data 

#### Facial reconstruction from MR/CT 

#### Post processing series that may include identifiers 

#### Structure reporting objects around the interpretation 

## The Imaging extension tables into OMOP (structural changes) 1st paper 

### Imaging Occurrence Table 

### Imaging Feature Table 

## How to incorporate anatomic vocabularies  

### Body part imaged 

### Location for imaging features 

## Incorporating the DICOM Vocabulary into OMOP (Semantics) 

### DML with Custom Concepts (3rd paper) 

## Conventions  

### Private Tags 

### Accession number linking 

### High Value Public Tags 

### How do we the link the images to the results derived from the clinical notes (The imaging diagnostic report) 

#### Compare image derived features to interpretation from imaging specialists 

#### Note the model similarity to the note/Note_NLP model used for NLP/LLM work. 

## Guide for harvesting your DICOM Sources into the OMOP CDM (ETL Guide) 

### Extracting the header data and ingesting into the measurements table 

### Data Quality tests they can run to assess their goal 

### DDL, DML 

### How would you index the DICOM archive for the ETL 

### How would keep current  

### Performance throttling needed for migration off of Production PACS systems.  Throughput concerns on the overall system. 

## Image Segmentation and Feature generation 

### The pipeline for taking imaging, apply algorithms, and generating imaging features with provenance 

### Querying the DICOM (image Data) 

### Version control of the algorithm used 

### How to generate concepts for radionomic features 

### Where is the feature location coding with a concept 

### Granularity 

### How do we link features together into imaging findings 

### Aka a finding is a nodule which has many features 

### How do we link imaging findings over time or across imaging modalities 

#### Episode and episode events tables 

Vocabulary issues around imaging findings 

Aka Radlex 