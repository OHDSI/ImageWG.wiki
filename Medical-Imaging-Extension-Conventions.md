> 📖**If you are new to the MI-CDM or OMOP medical imaging, we strongly recommend reading the *Book of OHDSI* chapter on Medical Imaging first.** <ADD LINK.>

## 💡 Getting started

The flowchart below provides a step-by-step guide for implementing the MI-CDM. Follow the workflow and answer each question to determine the appropriate implementation path for your institution.

For additional details and recommendations, refer to the corresponding numbered sections referenced in the flowchart.

<img width="900" height="400" alt="MI-CDM Convention - Page 1" src="https://github.com/user-attachments/assets/cf2b77bc-3ca2-4eea-b451-b9ca8e354673"/>

Note that results from radiology or other imaging reports are organized through the OMOP NLP_note table.  (see FAQ)  Conversely, DICOM Structured Report (SR) objects would be included in the methodology below.

### 1:  Installing OMOP.

Please refer to the Common Data Model Workgroup to initialize the OMOP CDM: https://github.com/OHDSI/CommonDataModel.

### 2:  Add Medical Imaging extension tables (needs a volunteer to validate at a different site; <put your name/institution here>)


    CREATE TABLE dbo.image_occurrence(
        image_occurrence_id integer NOT NULL,
        person_id integer NOT NULL,
        procedure_occurrence_id integer NOT NULL,
        visit_occurrence_id integer,
        anatomic_site_concept_id integer,
        wadors_uri varchar(10000),
        local_path varchar(10000),
        image_occurrence_date date NOT NULL,
        image_study_uid varchar(10000) NOT NULL,
        image_series_uid varchar(10000) NOT NULL,
        modality_concept_id integer NOT NULL
    );

    CREATE TABLE dbo.image_feature(
        image_feature_id integer NOT NULL,
        person_id integer NOT NULL,
        image_occurrence_id integer NOT NULL,
        image_feature_event_field_concept_id integer,
        image_feature_event_id integer,
        image_feature_concept_id integer NOT NULL,
        image_feature_type_concept_id integer NOT NULL,
        image_finding_concept_id integer,
        image_finding_id integer,
        anatomic_site_concept_id integer,
        alg_system varchar(10000),
        alg_datetime timestamp
    );

### 3: Add DICOM vocabulary as OMOP concepts <Standard concepts v. custom concepts - where are we now regarding vocab integration? - Jen>

### 4: Establish a process to extract DICOM headers from PACS/VNA or a local repository <Reviewer of 3 paragraphs below: your name>

Implementation approaches vary across institutions. The primary goal is to extract DICOM header metadata without disrupting clinical operations. Before extraction, assess the expected storage and computational requirements, particularly when working with large imaging archives.

Although DICOM image files can be large, the MI-CDM imaging extension requires only DICOM metadata and not the pixel data itself. Therefore, extracting headers separately from image pixels can substantially reduce storage and processing demands.

Another critical consideration is establishing a reliable linkage between DICOM data and the corresponding procedure or procedure order in the clinical data warehouse. Plan the de-identification workflow carefully, as de-identifying DICOM files before linkage may remove the identifiers required to connect imaging data with clinical records in the research database.

More details regarding accessing DICOM headers are [here](https://github.com/OHDSI/ImageWG/wiki/MI-Conv%3A-More-on-Extracting-DICOM-Headers).  <Author: Blake to write: code/process/architecture; also include     - How would you keep current? - Performance throttling needed for migration off of Production PACS systems.  Throughput concerns the overall system. )


### 5: Review proposed DICOM acquisition attribute list <This section needs a reviewer - <put your name here>>

DICOM metadata contains both standard (public) attributes and manufacturer-specific private attributes. The MI-CDM DICOM Concepts vocabulary currently includes standard DICOM attributes and values defined by the DICOM standard. Private attributes are not included because their definitions vary across manufacturers and implementations.

If your institution or research community relies on private attributes, we recommend creating custom concepts and mappings to incorporate them into your local implementation. Examples may include manufacturer-specific acquisition parameters, reconstruction settings, or other metadata not represented in the DICOM standard.

The proposed attribute list is intended to capture metadata that are commonly used for observational research, imaging phenotyping, cohort discovery, and data quality assessment. Because DICOM files contain thousands of potential attributes, loading every available attribute may increase storage and processing requirements without providing meaningful research value.

We encourage implementers to review the proposed attribute list and identify any frequently requested attributes that are missing. Feedback from the community will help refine future versions of the vocabulary and recommended attribute sets. Current proposed attribute lists are available for MR, CT, and mammography (MG) imaging modalities.

More details regarding proposed high value DICOM attributes are [here](https://github.com/OHDSI/ImageWG/wiki/MI-Conv%3A-More-on-DICOM-Attribute-lists).  <Author: Kyulee>

### 6: ETL DICOM Acquisition Attributes <needs an author for 2 paragraph summary <put your name here>>

At this point, you should understand how to access the DICOM headers and which DICOM acquisition attributes you plan to extract.  However, there is variability across modality manufacturers and institutions in the values (contents) of an attribute.

It is essential that, as a community, we come to a common understanding and use standard conventions for ETL extraction to improve consistency of data to enable sharable cohort definitions across institutions.  

SHOULD we walk through every row of the image_occurrence and image_feature table? e.g., The DICOM attribute number is converted to an OMOP (custom) concept.  This concept value is used in the "measurement_concept_id" field.  If so, do this on the linked page, not here.

EXAMPLE: I think perhaps a diagram of a DICOM header and the corresponding rows in OMOP tables?  Similar to the OMOP MI CDM paper in SIIM JIIM, but only include DICOM acquisition attributes (for now).

<add details>
    - Extracting the header data and ingesting it into the measurements table 
    - Data Quality tests they can run to assess their goal 

More details regarding DICOM Acquisition Attribute ETL Conventions are [here](https://github.com/OHDSI/ImageWG/wiki/MI-Conv%3A-More-on-DICOM-ETL-Conventions). <Author:  NEEDS ONE>


### 7: Do you have image-derived features? <needs a reviewer for 2 paragraphs below - <put your name here>>

Image-derived features are findings or measurements generated directly from image pixels. Examples include outputs from image analysis algorithms, artificial intelligence models, segmentation results, radiomics features, and DICOM Structured Reports (SR).

These features should be stored in the Image_feature table and linked to the corresponding Image_occurrence record to preserve provenance.

Features extracted from radiology reports are not considered image-derived features. Instead, they should be represented using the OMOP NOTE and NOTE_NLP tables and linked to the corresponding Image_occurrence record when appropriate.

### 8: Have you implemented the MI-CDM? <needs a reviewer for 2 paragraphs below - <put your name here>>

Before loading image-derived features, the source imaging series should already be represented in the Image_occurrence table. This linkage is essential for maintaining provenance and documenting the origin of each derived feature.

By linking records in Image_feature to Image_occurrence, researchers can determine which image was used to generate a feature, measurement, or algorithm result. This provenance information supports reproducibility, validation, and downstream analysis.

### 9: Do you have standardized concepts for the features? <needs a reviewer for 2 paragraphs below- <put your name here>>

Image-derived features should be represented using standardized concepts from existing OMOP vocabularies. Standardized concepts improve interoperability, enable consistent analysis across institutions, and support federated research.

Depending on the feature, appropriate vocabularies may include LOINC, SNOMED CT, DICOM, or other OMOP-supported terminologies. Future versions of MI-CDM are expected to incorporate concepts from the Radiology Lexicon (RadLex) to better support radiology-specific findings and imaging phenotypes.

If a suitable standardized concept is not available, define a custom concept as described in Section 11.

### 10: ETL Image features <needs an author <put your name here>>

<add details>
    - considerations for specific anatomical sites
    - considerations for radiomics standards/vocabulary

More details regarding ETL Conventions for Image Features is here. <need AUTHOR>

### 11: Define custom concepts <needs a reviewer for 2 paragraphs below - <put your name here>>

When a required imaging feature, finding, or algorithm output cannot be represented using an existing standardized concept, implementers may create custom concepts following OMOP CDM conventions.

OHDSI recommends assigning custom concept identifiers within the 2-billion range to avoid conflicts with concepts distributed through the standard OMOP vocabularies. Custom concepts should be clearly documented and maintained locally to support reproducibility and future vocabulary harmonization efforts.

### FAQ
 - Linking imaging features and results from radiology reports
 - Compare image-derived features to interpretation from imaging specialists 
 - Note the model similarity to the note/Note_NLP model used for NLP/LLM work. 
 - The pipeline for taking imaging, applying algorithms, and generating imaging features with provenance 
 - How to generate concepts for radionomic features 
 - Where is the feature location coding with a concept 
 - Granularity 
 - How do we link features together into imaging findings 
 - Version control of the algorithm used 
 - Aka a finding is a nodule which has many features 
 - How do we link imaging findings over time or across imaging modalities 
 - Episode and episode events tables 
 - Vocabulary issues around imaging findings (e;g., RadLex)
