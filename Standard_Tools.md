### Common options to all tools

Control the verbose with "-v":
* -v0 : no verbose
* -v1 : small verbose
* -v2 : more verbose
* -v3 : even more verbose
* -v4 : still not get it ?

----
### Create an empty database: `sydCreateDatabase`
    sydCreateDatabase StandardDatabase synfrizz.db synfrizz-data

- `StandardDatabase`: type of the database (define the schema, i.e. the list of tables)
- `synfrizz.db`: filename of the database (sqlite format)
- `synfrizz-data`: folder where to store the image (same path than previous filename) ; will be created


---
### Basic record insertion: `sydInsert`

When the table is simple (a Patient for example), it is be possible to insert a new record with: 

    sydInsert synfrizz.db Patient zh 1 100 012XYZ123

With: 
- `synfrizz.db`: filename of the database
- `Patient`: name of the table
- `zh`: name of the patient
- `1`: study_id of the patient in the study (not the id in the db !!)
- `100`: weight of the patient in kg
- `012XYZ123`: dicom id of the patient
- the last 2 fields are optional.

Other example: 

    sydInsert synfrizz.db Radionuclide Indium111 67.313

The `sydInsert` tool do not work for all type of table, that can required more complex processing. 

---
### Delete a record: `sydDelete`

    sydDelete synfrizz.db Patient 13 4 12

With: 
- `synfrizz.db`: filename of the database
- `Patient`: name of the table
- `13 4 12`: list of id of the patients to be deleted 

---
### Display records of a table: `sydDump`

Very basic display of the records of a table:

    sydDump synfrizz.db DicomSerie 

With: 
- `synfrizz.db`: filename of the database
- `DicomSerie`: name of the table

Note that without the second argument, `sydDump` list all the available tables and the number of records by tables.
     sydDump synfrizz.db 
     Database schema: StandardDatabase
     Database folder: synfrizz-data
     Table 	      DicomFile      60698 elements
     Table 	     DicomSerie       1352 elements
     Table 	           File      75531 elements
     Table 	          Image         20 elements
     Table 	      Injection         27 elements
     Table 	        Patient         19 elements
     Table 	   Radionuclide          2 elements
     Table 	   RoiMaskImage          6 elements
     Table 	        RoiType          1 element
     Table 	            Tag          9 elements
     Table 	      Timepoint          0 element


---
### Insert Dicom 

    sydInsertDicom -v1 synfrizz.db zh Indium111 data/zh -f
    sydInsertDicom -v1 synfrizz.db jm Indium111 data/jm


    sydFindDicom synfrizz.db zh XCT -v1

    sydDelete synfrizz.db DicomSerie `sydFindDicom synfrizz.db zh XCT -v1`

    sydInsert synfrizz.db Tag "init_dicom" "Initial conversion from dicom"

    // Find the 3D spect images:
    sydFindDicom synfrizz.db jm IRACSCRR "(FOV" -m 0.3
    // Find the 2D planar image
    sydFindDicom synfrizz.db jm ENTIER -m 300 -v 2
    // Find the CT
    sydFindDicom synfrizz.db jm CT

    sydFindDicom synfrizz.db jm IRACSCRR "(FOV" -m 0.3 -v1

    sydStitchDicom -v1 synfrizz.db "init_dicom spect" `sydFindDicom synfrizz.db jm IRACSCRR "(FOV" -m 0.3`

    sydInsertImageFromDicom -v1 synfrizz.db init_dicom  `sydFindDicom synfrizz.db jm CT`


    clitkExtractPatient -i synfrizz-data/jm/CT_178.mhd -o p.mhd -v --verboseStep
    sydInsertRoiMaskImage synfrizz.db body 310 p.mhd
    sydCropImage synfrizz.db 178 -l 183
