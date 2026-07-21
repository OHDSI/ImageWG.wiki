## This page contains ETL Conventions extracting Acquisition Attributes from DICOM Headers.  The goal of this web page is to establish consistency in ETL values across many sites to enable sharable cohort definitions.

## Give ONE example of a DICOM attributed being mapped to Image_occurrence, image_feature, and Measurement Tables.

## Linking other OMOP Tables

### Linking Imaging procedures to Episodes

and episode events tables

## Design and volume considerations

### OMOP row per Series, row per Instance

Some DICOM Attributes are defined at the Study, Series, or Instance Levels.  Most attributes for image processing are defined at the Series level.  Some are defined at the Instance level, but often do not change within a Series.

Depending on the use case (i.e., the phenotypes that you need to solve your clinical problem definition), it is generally recommended to create one OMOP row per Series.  For attributes which change significantly within a series, it may be necessary to create one OMOP row per instance.  Note that this will increase the size of the OMOP database dramatically.

## Individual DICOM Acquisition Attribute values

### Anatomy (Body part)



### Extracting DICOM SR content

