
# Adding Imaging to the OMOP CDM

## Decision tree - Getting started

Jen's diagram goes HERE   add step numbers into each diagram block -> these become section headings

Do you have standard OMOP CDM installed?

Yes:  Add Medical Imaging extension tables
No:   Install OMOP CDM (back to step 1)

from add MI tables:  Add DICOM vocabulary (as OMOP concepts)

do you have access to DICOM headers?
>>
yes: do you know which DICOM attributes (tags) you plan to harvest?

no: review proposed DICOM attribute list

from yes above: review DICOM attribute ETL conventions 
then insert attributes into MI CDM image_occurrence and measurement tables
<<
no access to DICOM headers:  every institution is different, but consider....
>>
do you have image driven features available?
yes: leverage image_occurrence table that was just populated to follow the provenance; find standarized vocab for your features (RadLex concepts not yet available, but phase 2)
no: done




## 

##