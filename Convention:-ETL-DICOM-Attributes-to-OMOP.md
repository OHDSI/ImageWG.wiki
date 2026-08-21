<h1>ETL Guide for Loading DICOM Data into OMOP Using MI-CDM</h1>

<h2>Table of Contents</h2>

<ul> <li><a href="#1-overview">1. Overview</a></li> <li><a href="#2-prerequisites">2. Prerequisites</a></li> <li><a href="#3-create-the-mi-cdm-tables-and-load-dicom-concepts">3. Create the MI-CDM Tables and Load DICOM Concepts</a> <ul> <li><a href="#31-load-the-dicom-custom-concepts">3.1 Load the DICOM Custom Concepts</a></li> <li><a href="#32-image_occurrence">3.2 IMAGE_OCCURRENCE</a></li> <li><a href="#33-image_feature">3.3 IMAGE_FEATURE</a></li> </ul> </li> <li><a href="#4-load-the-image_occurrence-table">4. Load the IMAGE_OCCURRENCE Table</a></li> <li><a href="#5-load-dicom-attributes-into-measurement">5. Load DICOM Attributes into MEASUREMENT</a></li> <li><a href="#6-load-image-derived-findings-and-features">6. Load Image-Derived Findings and Features</a></li> <li><a href="#7-store-quantitative-feature-results-in-measurement">7. Store Quantitative Feature Results in MEASUREMENT</a></li> <li><a href="#8-recommended-etl-sequence">8. Recommended ETL Sequence</a></li> <li><a href="#9-data-quality-checks">9. Data Quality Checks</a></li> <li><a href="#10-expected-result">10. Expected Result</a></li> </ul>

<h2>1. Overview</h2>

<p>
The Medical Imaging Common Data Model (MI-CDM) extends the OMOP Common Data Model to support medical imaging metadata and image-derived findings. At a high level:
</p>

<ul>
  <li>DICOM study and series metadata are transformed and loaded into the <code>IMAGE_OCCURRENCE</code> and <code>MEASUREMENT</code> tables.</li>
  <li>The <code>IMAGE_OCCURRENCE</code> table serves as the imaging catalog and links each imaging series to the corresponding patient, clinical procedure, and, when available, visit.</li>
  <li>Additional DICOM attributes, such as acquisition parameters, are stored in the OMOP <code>MEASUREMENT</code> table.</li>
  <li>Image-derived findings and features, such as pulmonary nodules, lesion morphology, or nodule size, are represented using the <code>IMAGE_FEATURE</code> and <code>MEASUREMENT</code> tables.</li>
  <li>All derived findings and measurements should retain links to the source image to preserve provenance.</li>
</ul>

<h2>ETL Workflow</h2>

<p>
The overall DICOM-to-OMOP ETL workflow is summarized below. DICOM metadata are first linked to the corresponding OMOP patient and imaging procedure. Core series-level information is stored in <code>IMAGE_OCCURRENCE</code>, while additional acquisition metadata are stored in <code>MEASUREMENT</code>. If image-derived findings are available, they are represented using <code>IMAGE_FEATURE</code> and linked measurements.
</p>

Have a question?  Post questions or issues to [forums.ohdsi.org](https://forums.ohdsi.org/) with the tag **#imaging** and we will get right back to you!

```mermaid
flowchart TD
    A[DICOM Files / Metadata] --> B[Extract DICOM Metadata]
    C[DICOM Custom Concepts] --> D[Load Concepts into OMOP Vocabulary]

    B --> E[Resolve PERSON]
    B --> F[Link Imaging Study to PROCEDURE_OCCURRENCE]

    E --> G[Create IMAGE_OCCURRENCE]
    F --> G
    D --> G

    G --> H[Core Imaging Metadata<br/>IMAGE_OCCURRENCE]
    G --> I[Additional DICOM Attributes<br/>MEASUREMENT]

    I --> J[Link to IMAGE_OCCURRENCE<br/>using measurement_event_id]

    G --> K{Image-Derived<br/>Features Available?}

    K -->|No| L[ETL Complete]
    K -->|Yes| M[Create IMAGE_FEATURE]

    M --> N[Finding and Visual<br/>Characteristics]
    M --> O[Quantitative or Coded Result<br/>MEASUREMENT]

    O --> P[Link MEASUREMENT<br/>to IMAGE_FEATURE]
    N --> Q[Preserve Image and<br/>Finding Provenance]
    P --> Q

    Q --> L
```

<h2>2. Prerequisites</h2>

<p>
Before beginning the ETL process, the following components should be available:
</p>

<ol>
  <li>An existing OMOP CDM implementation containing the relevant patient and procedure data.</li>
  <li>DICOM metadata extracted into a machine-readable format, such as JSON or another structured key-value representation.</li>
  <li>A method for linking each imaging study or series to the corresponding OMOP <code>PROCEDURE_OCCURRENCE</code> record.</li>
  <li>A destination database in which the MI-CDM extension tables and associated OMOP records will be stored.</li>
  <li>A method for locating or retrieving the source DICOM files, such as a local file path or DICOMweb WADO-RS URI.</li>
</ol>

<p>
The ETL process assumes that imaging metadata can be associated with the correct patient and clinical imaging procedure. Patient identifiers and imaging identifiers should be handled in accordance with institutional privacy and governance requirements.
</p>

<h2>3. Create the MI-CDM Tables and Load DICOM Concepts</h2>

<p>
Before loading imaging data, create the <code>IMAGE_OCCURRENCE</code> and <code>IMAGE_FEATURE</code> tables and load the custom DICOM concepts used to represent DICOM attributes and coded values.
</p>

<h3>3.1 Load the DICOM Custom Concepts</h3>

<p>
The custom DICOM concepts should be loaded into the OMOP vocabulary tables before transforming DICOM metadata.
</p>

<p>
The staging file is available from the DICOM2OMOP GitHub repository:
</p>

<p>
<a href="https://github.com/paulnagy/DICOM2OMOP/blob/main/files/OMOP%20CDM%20Staging/omop_table_staging_v5.csv">
DICOM2OMOP OMOP CDM Staging Vocabulary File
</a>
</p>

<p>The file includes custom concept identifiers for:</p>

<ul>
  <li>DICOM attributes</li>
  <li>DICOM data elements</li>
  <li>Many DICOM Coded String (<code>CS</code>) values</li>
</ul>

<p>
The file does not include every possible <code>CS</code> value. Implementers may therefore need to create additional custom concepts for locally observed or currently unsupported values.
</p>

<p>
The custom concepts should be loaded into the appropriate OMOP vocabulary tables according to the OMOP vocabulary loading conventions. Any locally created concepts should use an institutionally managed custom concept range and should be documented for reproducibility.
</p>

<h3>3.2 IMAGE_OCCURRENCE</h3>

<p>
The <code>IMAGE_OCCURRENCE</code> table catalogs imaging series and connects them to the corresponding patient, procedure, visit, modality, anatomical site, and source file location.
</p>

<pre><code>CREATE TABLE dbo.image_occurrence (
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
</code></pre>

<p>
Each row should represent one imaging series. Consequently, a single DICOM study containing multiple series will generate multiple <code>IMAGE_OCCURRENCE</code> records with the same Study Instance UID but different Series Instance UIDs.
</p>

<h3>3.3 IMAGE_FEATURE</h3>

<p>
The <code>IMAGE_FEATURE</code> table represents imaging findings and their associated visual characteristics, provenance, anatomical location, and algorithm information.
</p>

<pre><code>CREATE TABLE dbo.image_feature (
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
</code></pre>

<h2>4. Load the IMAGE_OCCURRENCE Table</h2>

<p>
The <code>IMAGE_OCCURRENCE</code> table provides the central link between the clinical OMOP data and the source imaging data. At minimum, the ETL process should extract the following DICOM attributes:
</p>

<table>
  <thead>
    <tr>
      <th>DICOM Attribute</th>
      <th>Tag</th>
      <th>MI-CDM Use</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Study Date</td>
      <td><code>(0008,0020)</code></td>
      <td><code>image_occurrence_date</code></td>
    </tr>
    <tr>
      <td>Patient ID</td>
      <td><code>(0010,0020)</code></td>
      <td>Used to resolve <code>person_id</code></td>
    </tr>
    <tr>
      <td>Modality</td>
      <td><code>(0008,0060)</code></td>
      <td>Mapped to <code>modality_concept_id</code></td>
    </tr>
    <tr>
      <td>Body Part Examined</td>
      <td><code>(0018,0015)</code></td>
      <td>Mapped to <code>anatomic_site_concept_id</code></td>
    </tr>
    <tr>
      <td>Study Instance UID</td>
      <td><code>(0020,000D)</code></td>
      <td><code>image_study_uid</code></td>
    </tr>
    <tr>
      <td>Series Instance UID</td>
      <td><code>(0020,000E)</code></td>
      <td><code>image_series_uid</code></td>
    </tr>
  </tbody>
</table>

<p>
Additional source-system fields, such as Accession Number, may be required to link the image to its corresponding clinical procedure.
</p>

<h3>4.1 Assign the IMAGE_OCCURRENCE Identifier</h3>

<p>
Create a unique <code>image_occurrence_id</code> for each imaging series. The identifier must be unique within the destination database and should not be derived directly from protected patient information.
</p>

<h3>4.2 Resolve the Patient Identifier</h3>

<p>
Use the DICOM Patient ID or another locally maintained crosswalk to identify the corresponding OMOP <code>person_id</code>.
</p>

<p>
The source patient identifier should not be stored in <code>IMAGE_OCCURRENCE</code> unless required for local ETL auditing and permitted by institutional governance. Any temporary patient-matching tables should be protected and removed or restricted after the ETL process is complete.
</p>

<h3>4.3 Link the Image to PROCEDURE_OCCURRENCE</h3>

<p>
Each <code>IMAGE_OCCURRENCE</code> record should be linked to the OMOP <code>PROCEDURE_OCCURRENCE</code> record representing the clinical imaging procedure.
</p>

<p>Possible linkage fields include:</p>

<ul>
  <li>Accession Number</li>
  <li>Study Instance UID</li>
  <li>Imaging order identifier</li>
  <li>Procedure date and patient identifier</li>
  <li>A locally maintained imaging-to-procedure crosswalk</li>
</ul>

<p>
Accession Number is often the most practical linkage field when it is available in both the imaging and clinical source systems. When an exact identifier is unavailable, combinations of patient, procedure date, modality, and procedure code may be used, but these matching rules should be validated carefully.
</p>

<p>
The resulting <code>procedure_occurrence_id</code> is stored in <code>IMAGE_OCCURRENCE</code>. The <code>visit_occurrence_id</code> is optional and may be populated when the corresponding visit can be identified reliably.
</p>

<h3>4.4 Store the Imaging Date</h3>

<p>
Map DICOM Study Date <code>(0008,0020)</code> to <code>image_occurrence_date</code>.
</p>

<p>
If Study Date is unavailable or unreliable, another imaging timestamp may be used according to a documented institutional convention. The selected date should consistently represent when the imaging study was acquired rather than when it was processed or loaded.
</p>

<h3>4.5 Store the Study and Series Identifiers</h3>

<ul>
  <li>Map Study Instance UID <code>(0020,000D)</code> to <code>image_study_uid</code>.</li>
  <li>Map Series Instance UID <code>(0020,000E)</code> to <code>image_series_uid</code>.</li>
</ul>

<p>
These identifiers preserve the DICOM study-series hierarchy and allow multiple series from the same study to be grouped together.
</p>

<h3>4.6 Store the File Location or DICOM URI</h3>

<p>
At least one method of locating or retrieving the source images should be recorded:
</p>

<ul>
  <li>Store a DICOMweb WADO-RS URI in <code>wadors_uri</code>; or</li>
  <li>Store a local or institutional file path in <code>local_path</code>.</li>
</ul>

<p>
The stored location should allow an authorized user or system to retrieve the DICOM objects associated with the <code>IMAGE_OCCURRENCE</code> record.
</p>

<p>
Direct URLs containing temporary credentials, access tokens, or other secrets should not be stored. Access should instead be managed through the institution's authentication and authorization infrastructure.
</p>

<h3>4.7 Map Modality</h3>

<p>
Map DICOM Modality <code>(0008,0060)</code> to a corresponding DICOM custom concept and store the resulting concept identifier in <code>modality_concept_id</code>.
</p>

<p>
For example, DICOM values such as <code>CT</code>, <code>MR</code>, and <code>US</code> should be mapped to their corresponding modality concepts. The original DICOM value may be retained in an ETL staging table for traceability.
</p>

<h3>4.8 Map Body Part Examined</h3>

<p>
Map Body Part Examined <code>(0018,0015)</code> to a standardized anatomical concept and store the result in <code>anatomic_site_concept_id</code>.
</p>

<p>
Body Part Examined values frequently contain local spelling variations, abbreviations, compound values, and nonstandard terms. The ETL process may therefore require:
</p>

<ol>
  <li>Normalization of capitalization and whitespace.</li>
  <li>Removal or standardization of punctuation.</li>
  <li>Mapping of synonyms and local terms.</li>
  <li>Mapping of compound values to an appropriate broader anatomical concept.</li>
  <li>Assignment of an unmapped or zero concept when no reliable mapping is available.</li>
</ol>

<p>
The source value should be retained in the staging data or mapping table to support review and future vocabulary improvements.
</p>

<h2>5. Load DICOM Attributes into MEASUREMENT</h2>

<p>
DICOM metadata that are not represented as core <code>IMAGE_OCCURRENCE</code> fields may be stored in the OMOP <code>MEASUREMENT</code> table. This approach supports flexible representation of acquisition parameters without adding a separate column for every possible DICOM attribute.
</p>

<p>Examples include:</p>

<ul>
  <li>Slice Thickness</li>
  <li>Repetition Time</li>
  <li>Echo Time</li>
  <li>Inversion Time</li>
  <li>Flip Angle</li>
  <li>Magnetic Field Strength</li>
  <li>Photometric Interpretation</li>
  <li>Scanning Sequence</li>
  <li>Sequence Variant</li>
</ul>

<h3>5.1 Select the Attributes to Ingest</h3>

<p>
Before loading DICOM metadata, determine which attributes should be included. Common strategies include:
</p>

<ul>
  <li>Loading all available attributes that can be represented reliably.</li>
  <li>Loading a predefined list of attributes relevant to anticipated research use cases.</li>
  <li>Loading attributes based on their DICOM Value Representation.</li>
  <li>Loading only attributes that meet a minimum completeness threshold.</li>
  <li>Loading attributes required for a specific imaging cohort or analytical workflow.</li>
</ul>

<p>
Loading every available DICOM attribute may produce a very large <code>MEASUREMENT</code> table and may include attributes with little analytical value. A curated attribute list is therefore often preferable for an initial implementation.
</p>

<p>
Long free-text attributes are generally discouraged because the <code>MEASUREMENT</code> table is primarily designed for structured values. Free-text content may contain protected health information and may be more appropriately handled in a dedicated text-processing workflow.
</p>

<h3>5.2 Decide How to Handle Multi-Valued Attributes</h3>

<p>
Some DICOM attributes contain multiple values. Before ETL, define a consistent strategy for each selected attribute.
</p>

<p>Possible approaches include:</p>

<ul>
  <li>Store each value as a separate <code>MEASUREMENT</code> record.</li>
  <li>Store only the first value.</li>
  <li>Transform the values into a predefined structured representation.</li>
  <li>Exclude the attribute when its multiple values cannot be interpreted consistently.</li>
</ul>

<p>
When each value is stored separately, the records should share the same <code>measurement_concept_id</code> and <code>measurement_event_id</code>. A local ordering field or ETL convention may be needed when the order of the values is analytically meaningful.
</p>

<p>
The selected approach should be documented for each multi-valued attribute rather than applying a single rule without considering the attribute's meaning.
</p>

<h3>5.3 Map the DICOM Attribute to MEASUREMENT</h3>

<p>
DICOM metadata are typically extracted as key-value pairs. Each selected DICOM attribute should be mapped to a DICOM custom concept representing that attribute.
</p>

<table>
  <thead>
    <tr>
      <th>DICOM Metadata Component</th>
      <th>OMOP MEASUREMENT Field</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>DICOM attribute or tag</td>
      <td><code>measurement_concept_id</code></td>
    </tr>
    <tr>
      <td>Numeric value</td>
      <td><code>value_as_number</code></td>
    </tr>
    <tr>
      <td>Standardized coded value</td>
      <td><code>value_as_concept_id</code></td>
    </tr>
    <tr>
      <td>Original value</td>
      <td><code>measurement_source_value</code></td>
    </tr>
    <tr>
      <td>DICOM attribute concept</td>
      <td><code>measurement_source_concept_id</code></td>
    </tr>
  </tbody>
</table>

<p>
The exact source value should be preserved in <code>measurement_source_value</code>, even when the value has also been converted into a number or standardized concept.
</p>

<h3>5.4 Store Numeric Values</h3>

<p>
Numeric DICOM values should be parsed and stored in <code>value_as_number</code>.
</p>

<p>Examples include:</p>

<ul>
  <li>Slice Thickness</li>
  <li>Repetition Time</li>
  <li>Echo Time</li>
  <li>Inversion Time</li>
  <li>Flip Angle</li>
  <li>Magnetic Field Strength</li>
</ul>

<p>
Units should be stored using <code>unit_concept_id</code> when an appropriate standardized unit concept is available. The ETL process should confirm the expected unit from the DICOM standard and should not infer a different unit solely from the observed numeric range.
</p>

<p>
The original DICOM representation should also be stored in <code>measurement_source_value</code>.
</p>

<h3>5.5 Store Coded Values</h3>

<p>
Coded-string attributes, particularly attributes with the DICOM Value Representation <code>CS</code>, should be mapped to DICOM custom concepts when available.
</p>

<p>Examples include:</p>

<ul>
  <li>Photometric Interpretation</li>
  <li>Scanning Sequence</li>
  <li>Sequence Variant</li>
  <li>MR Acquisition Type</li>
  <li>Scan Options</li>
</ul>

<p>
The coded value should be stored in <code>value_as_concept_id</code>, while the original DICOM value should be stored in <code>measurement_source_value</code>.
</p>

<p>
The DICOM custom concept file contains many, but not all, possible <code>CS</code> values. Values that are not available in the provided concept set may require the creation of additional custom concepts. Unmapped values should retain the original source value and follow the institution's convention for unmapped concepts.
</p>

<h3>5.6 Preserve Image Provenance</h3>

<p>
Each DICOM-derived <code>MEASUREMENT</code> record should link back to its source <code>IMAGE_OCCURRENCE</code> record.
</p>

<ul>
  <li>Populate <code>measurement_event_id</code> with the corresponding <code>image_occurrence_id</code>.</li>
  <li>Populate <code>meas_event_field_concept_id</code> with the concept representing <code>IMAGE_OCCURRENCE.image_occurrence_id</code>.</li>
</ul>

<p>
This relationship indicates which imaging series produced the measurement and allows users to retrieve the associated study, procedure, modality, and source file.
</p>

<h2>6. Load Image-Derived Findings and Features</h2>

<p>
Image-derived information may originate from:
</p>

<ul>
  <li>An image-analysis algorithm</li>
  <li>A radiologist-created structured report</li>
  <li>Manual image annotation</li>
  <li>A segmentation or quantitative imaging pipeline</li>
  <li>Another structured image-processing system</li>
</ul>

<p>
Examples include pulmonary nodules, liver cysts, fractures, lesion shape, margin characteristics, and quantitative measurements such as nodule diameter or organ volume.
</p>

<p>
The <code>IMAGE_FEATURE</code> table stores the semantic description and provenance of the finding. Numeric or coded results associated with the feature are stored in the OMOP <code>MEASUREMENT</code> table.
</p>

<h3>6.1 Identify the Source Image</h3>

<p>
Populate <code>image_occurrence_id</code> with the imaging series from which the finding or feature was derived.
</p>

<p>
This link is required to preserve provenance between the derived result and its source image.
</p>

<p>
When a finding is derived from multiple series, the implementation should define whether to:
</p>

<ul>
  <li>Link the feature to the primary source series.</li>
  <li>Create one feature record for each contributing series.</li>
  <li>Use a locally defined convention for multi-series provenance.</li>
</ul>

<h3>6.2 Represent the Imaging Finding</h3>

<p>
The <code>image_finding_concept_id</code> describes the primary lesion, abnormality, or clinical finding identified in the image.
</p>

<p>Examples include:</p>

<ul>
  <li>Pulmonary nodule</li>
  <li>Liver cyst</li>
  <li>Bone fracture</li>
  <li>Intracranial hemorrhage</li>
  <li>Pleural effusion</li>
</ul>

<p>
The finding concept answers the question: <strong>What was identified in the image?</strong>
</p>

<h3>6.3 Represent the Detailed Feature</h3>

<p>
The <code>image_feature_concept_id</code> describes a visual characteristic or attribute of the finding.
</p>

<p>Examples include:</p>

<ul>
  <li>Irregular border</li>
  <li>Spiculated margin</li>
  <li>Smooth margin</li>
  <li>Calcification</li>
  <li>Ground-glass appearance</li>
</ul>

<p>
The feature concept answers the question: <strong>What characteristic of the finding was observed?</strong>
</p>

<p>
A single finding may have several associated feature records. For example, one pulmonary nodule may be associated with spiculated margins, partial calcification, and an upper-lobe location.
</p>

<h3>6.4 Group Related Features</h3>

<p>
Use <code>image_finding_id</code> as a grouping identifier for records that describe the same finding.
</p>

<p>
For example, all of the following records may share the same <code>image_finding_id</code>:
</p>

<ul>
  <li>Pulmonary nodule</li>
  <li>Spiculated margin</li>
  <li>Right lower lobe location</li>
  <li>Maximum diameter of 12 mm</li>
</ul>

<p>
The identifier is a local grouper rather than a standardized clinical concept. It allows multiple characteristics and measurements to be associated with one lesion or finding.
</p>

<h3>6.5 Represent the Detailed Anatomical Site</h3>

<p>
Use <code>anatomic_site_concept_id</code> in <code>IMAGE_FEATURE</code> to represent the specific location of the finding.
</p>

<p>
This field should be more granular than the anatomical site recorded for the overall imaging series when that level of detail is available.
</p>

<p>For example:</p>

<ul>
  <li><code>IMAGE_OCCURRENCE.anatomic_site_concept_id</code>: Lung</li>
  <li><code>IMAGE_FEATURE.anatomic_site_concept_id</code>: Right lower lobe of lung</li>
</ul>

<h3>6.6 Record the Feature Source</h3>

<p>
Use <code>image_feature_type_concept_id</code> to indicate how the feature was generated.
</p>

<p>Examples may include:</p>

<ul>
  <li>Imaging algorithm</li>
  <li>DICOM Structured Report</li>
  <li>Manual annotation</li>
  <li>Radiologist interpretation</li>
</ul>

<p>
This distinction is important because the same feature may have different reliability, validation, and provenance depending on its source.
</p>

<h3>6.7 Record Algorithm Provenance</h3>

<p>
When the feature is generated by an algorithm, populate:
</p>

<ul>
  <li><code>alg_system</code> with the algorithm, software system, or model identifier.</li>
  <li><code>alg_datetime</code> with the date and time when the result was generated.</li>
</ul>

<p>
Whenever possible, the algorithm identifier should include enough information to distinguish versions, such as the model name and version number. Additional provenance, including software configuration, model parameters, or execution environment, may be maintained in a separate local provenance table when required.
</p>

<h2>7. Store Quantitative Feature Results in MEASUREMENT</h2>

<p>
Quantitative or coded values associated with an image feature should be stored in <code>MEASUREMENT</code>.
</p>

<p>Examples include:</p>

<ul>
  <li>Nodule diameter</li>
  <li>Lesion volume</li>
  <li>Hounsfield unit measurement</li>
  <li>Ejection fraction</li>
  <li>Segmented organ volume</li>
  <li>Algorithm confidence score</li>
</ul>

<p>
Populate the relevant <code>MEASUREMENT</code> fields, including:
</p>

<ul>
  <li><code>measurement_concept_id</code>: the type of quantitative or coded measurement.</li>
  <li><code>value_as_number</code>: the numeric result, when applicable.</li>
  <li><code>value_as_concept_id</code>: the standardized categorical result, when applicable.</li>
  <li><code>unit_concept_id</code>: the standardized unit.</li>
  <li><code>measurement_source_value</code>: the original result.</li>
  <li><code>measurement_event_id</code>: the related <code>image_occurrence_id</code>.</li>
  <li><code>meas_event_field_concept_id</code>: the concept representing <code>IMAGE_OCCURRENCE.image_occurrence_id</code>.</li>
</ul>

<p>
Then connect the <code>IMAGE_FEATURE</code> record to the corresponding <code>MEASUREMENT</code> record:
</p>

<ul>
  <li>Set <code>image_feature_event_field_concept_id</code> to <code>1147330</code>, representing the OMOP <code>MEASUREMENT</code> table.</li>
  <li>Set <code>image_feature_event_id</code> to the corresponding <code>measurement_id</code>.</li>
</ul>

<p>This creates the following provenance chain:</p>

<pre><code>PROCEDURE_OCCURRENCE
        |
        v
IMAGE_OCCURRENCE
        |
        +----------------------+
        |                      |
        v                      v
DICOM metadata            IMAGE_FEATURE
in MEASUREMENT                 |
                               v
                     Quantitative result
                       in MEASUREMENT
</code></pre>

<p>
For example, a 12 mm pulmonary nodule may be represented as:
</p>

<ul>
  <li><code>image_finding_concept_id</code>: Pulmonary nodule</li>
  <li><code>image_feature_concept_id</code>: Maximum diameter</li>
  <li><code>image_finding_id</code>: Local identifier for the nodule</li>
  <li><code>anatomic_site_concept_id</code>: Right lower lobe of lung</li>
  <li><code>image_feature_event_id</code>: The <code>measurement_id</code> containing the value 12</li>
  <li><code>image_feature_event_field_concept_id</code>: <code>1147330</code></li>
  <li><code>MEASUREMENT.value_as_number</code>: 12</li>
  <li><code>MEASUREMENT.unit_concept_id</code>: Millimeter</li>
  <li><code>MEASUREMENT.measurement_event_id</code>: Source <code>image_occurrence_id</code></li>
</ul>

<h2>8. Recommended ETL Sequence</h2>

<ol>
  <li>Create the <code>IMAGE_OCCURRENCE</code> and <code>IMAGE_FEATURE</code> tables.</li>
  <li>Load the DICOM custom concepts into the OMOP vocabulary tables.</li>
  <li>Review the available DICOM attribute and <code>CS</code> value concepts and create additional custom concepts when needed.</li>
  <li>Extract DICOM metadata into a structured staging table.</li>
  <li>Resolve each source patient to an OMOP <code>person_id</code>.</li>
  <li>Link each DICOM study to the corresponding <code>PROCEDURE_OCCURRENCE</code>.</li>
  <li>Create one <code>IMAGE_OCCURRENCE</code> record per imaging series.</li>
  <li>Map modality and anatomical site values to appropriate concepts.</li>
  <li>Store the WADO-RS URI or local file path.</li>
  <li>Select the DICOM attributes to load into <code>MEASUREMENT</code>.</li>
  <li>Define conventions for multi-valued attributes.</li>
  <li>Convert numeric and coded values into the appropriate OMOP fields.</li>
  <li>Link each DICOM-derived measurement to <code>IMAGE_OCCURRENCE</code>.</li>
  <li>Load image findings and visual characteristics into <code>IMAGE_FEATURE</code>.</li>
  <li>Load quantitative feature values into <code>MEASUREMENT</code>.</li>
  <li>Link each feature to its associated measurement.</li>
  <li>Perform data quality checks and reconcile rejected or unmapped records.</li>
</ol>

<h2>9. Data Quality Checks</h2>

<p>
The completed ETL should be evaluated for completeness, conformance, plausibility, linkage accuracy, and provenance.
</p>

<h3>9.1 Completeness</h3>

<p>Evaluate the proportion of records with:</p>

<ul>
  <li>A valid <code>person_id</code></li>
  <li>A valid <code>procedure_occurrence_id</code></li>
  <li>A Study Instance UID</li>
  <li>A Series Instance UID</li>
  <li>An imaging date</li>
  <li>A modality concept</li>
  <li>A source URI or file path</li>
  <li>A valid <code>measurement_event_id</code> for DICOM-derived measurements</li>
</ul>

<p>
The <code>visit_occurrence_id</code> is optional and should not be treated as a required completeness field.
</p>

<h3>9.2 Conformance</h3>

<p>Confirm that:</p>

<ul>
  <li>Concept identifiers exist in the relevant OMOP vocabulary tables.</li>
  <li>DICOM attributes are mapped to the expected custom concepts.</li>
  <li>Numeric values are stored in <code>value_as_number</code>.</li>
  <li>Coded values are stored in <code>value_as_concept_id</code>.</li>
  <li>Source values are retained in <code>measurement_source_value</code>.</li>
  <li>Dates and timestamps use the expected database formats.</li>
  <li>UIDs and source paths do not exceed the destination column limits.</li>
  <li>Multi-valued attributes follow the documented ETL convention.</li>
</ul>

<h3>9.3 Plausibility</h3>

<p>
Review numeric acquisition parameters for values outside expected clinical or technical ranges. Plausibility checks should consider modality, manufacturer, scanner model, protocol, and unit.
</p>

<p>
Extreme values should not automatically be removed because they may represent valid acquisition protocols. Instead, they should be flagged for review.
</p>

<h3>9.4 Linkage Validation</h3>

<p>Assess the accuracy of links among:</p>

<ul>
  <li>DICOM patient identifiers and <code>PERSON</code></li>
  <li>Imaging studies and <code>PROCEDURE_OCCURRENCE</code></li>
  <li><code>PROCEDURE_OCCURRENCE</code> and <code>VISIT_OCCURRENCE</code>, when available</li>
  <li><code>MEASUREMENT</code> and <code>IMAGE_OCCURRENCE</code></li>
  <li><code>IMAGE_FEATURE</code> and <code>IMAGE_OCCURRENCE</code></li>
  <li><code>IMAGE_FEATURE</code> and its associated <code>MEASUREMENT</code></li>
</ul>

<p>
Linkage rules and match rates should be documented. Ambiguous and unmatched records should be retained in an ETL exception table for investigation.
</p>

<h2>10. Expected Result</h2>

<p>After the ETL process is complete:</p>

<ul>
  <li>Clinical imaging procedures remain represented in the standard OMOP <code>PROCEDURE_OCCURRENCE</code> table.</li>
  <li>Imaging studies and series are discoverable through <code>IMAGE_OCCURRENCE</code>.</li>
  <li>Source DICOM objects can be located using a WADO-RS URI or local path.</li>
  <li>DICOM acquisition metadata are queryable through the OMOP <code>MEASUREMENT</code> table.</li>
  <li>Image findings and visual characteristics are represented in <code>IMAGE_FEATURE</code>.</li>
  <li>Quantitative image-derived results are represented in <code>MEASUREMENT</code>.</li>
  <li>All imaging metadata and derived features remain linked to their source images and clinical context.</li>
</ul>
