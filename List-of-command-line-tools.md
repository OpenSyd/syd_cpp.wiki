## Common options to all tools

Use the option `--db <mydb.db>` to indicate the database. If not set, the environment variable ` SYD_CURRENT_DB` is used. 

Control the verbose with `-v`:
* `-v0`: no verbose
* `-v1`: small verbose
* `-v2`: more verbose
* `-v3`: even more verbose
* `-v4`: still not get it ?

Tools list for all types of databases:
* `sydCreateDatabase <schema> <filename.db> <folder>`
* `sydInsert <table> [<arg>]`
* `sydDelete <table> <list_of_ids>`
* `sydFind <table> [<filter_pattern>] [-d for dump>] [-f print option]`
* `sydDump [<table>] [<list of ids>] [-f print option]`

Tools list for standard databases:
* `sydInsertDicom <patient> <injection> <folders>`
* `sydInsertImageFromDicom <tag> <list of dicom_ids>`
* `sydStitchDicom <tag> <dicom_ids>`
* `sydCropImage <list_of_image_ids>`
* `sydImageTag <add|rm> <tags> <list of image_ids>`
* `sydUpdateRadionuclide <name>`
* `sydInsertCalibration <tag> <image_id> <fov_ratio %>`
* `sydInsertDecayCorrectedImage  <tag> <list of image_ids>`
* `sydSubstituteRadionuclide <tag> <rad> <list of image_ids>`

<!---
 (future tools here)
--->

Tools that require third party tools (experimental):
* `syd_clitkExtractPatient <list_of_image_ids>`
* `syd_elastix <config> <fixed_image_id> <moving_images_id*>`
* `syd_transformix <transform_id> <image_id>`

## Tools for any type of database

----
### Create an empty database: `sydCreateDatabase`
    sydCreateDatabase StandardDatabase mydatabase.db mydatabase-data

- `StandardDatabase`: type of the database (define the schema, i.e. the list of tables)
- `mydatabase.db`: filename of the database (sqlite format)
- `mydatabase-data`: folder where to store the image (same path than previous filename) ; will be created


---
### Insert a new record in the db: `sydInsert`

When the table is simple (a Patient for example), it is be possible to insert a new record with:

    sydInsert Patient zh 1 100 012XYZ123

With:
- `Patient`: name of the table
- `zh`: name of the patient
- `1`: study_id of the patient in the study (not the id in the db !!)
- `100`: weight of the patient in kg
- `012XYZ123`: dicom id of the patient
- the last 2 fields are optional but the sequence must be respected.
Consider using `nan` if you want to leave an empty field i.e. if you do not want to specify the patient weight, the command line will be
    sydInsert Patient zh 1 nan 012XYZ123

Other example:

    sydInsert  Radionuclide Indium111 67.313

The `sydInsert` tool do not work for all type of table, that can required more complex processing.

---
### Delete a record: `sydDelete`

    sydDelete Patient 13 4 12

With:
- `Patient`: name of the table
- `13 4 12`: list of id of the patients to be deleted

---
### Find ids of records in a table: `sydFind`

Perform a kind of 'grep' on the records of a table and display the ids of the record that match.

    sydFind DicomSerie SPECT TOMO

With:
- `DicomSerie`: name of the table
- `some words`: list of words to be matched
- `[-e anotherword]`: word to be excluded (multiple)
- `-d`: dump record instead of writing only ids.
- `-f`: format option for dump, see `sydDump`

---
### Display records of a table: `sydDump`

Basic display of the records of a table:

    sydDump DicomSerie 1 53 32 30

With:
- `DicomSerie`: name of the table
- `ids`: list of ids to be displayed
- `[-f format]`: output format (give `-f help` for help)

Useful when combined with `sydFind` (with `-d` options or pipe):

    sydFind  DicomSerie Planar | sydDump DicomSerie

Note that without the argument, `sydDump` list all the available tables and the number of records by tables.

     sydDump
     Database schema: StandardDatabase
     Database folder: mydatabase-data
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

---

## Tools specific for StandardDatabase

---
### Insert Dicom in the database: `sydInsertDicom`

Look for dicom in a given folder and insert them in the database.

    sydInsertDicom zh Indium111 myfolder/

- `zh`: name of the patient, the dicom will be associated with this patient
- `Indium111`: name of an injection (must exist in the database before)
- `myfolder/`: folder to look for dicoms

The `dicom_patient_uid` of the dicoms will be compared to the one of the patient in the database. Use option `-f` to force ignoring this test and update the database with the uid read in the dicom.

---
### Search into the Dicom description: `sydFindDicom`

This tool look for a given pattern in the description fields of the dicom images.

    sydFindDicom zh SPECT Total

- `zh`: name of the patient. Can be "all".
- `SPECT Total`: find every dicom with this two words in the description
- `-v0`: display the id of the found dicoms
- `-v1`: display information on the found dicoms
- `-v2`: display also the (first) filename of the found dicoms
- `-m 1.2`: skip a line when the acquisition date between two dicoms is greater than 1.2 hours

    sydDelete DicomSerie `sydFindDicom mydatabase.db zh XCT -v1`

    sydInsert Tag "init_dicom" "Initial conversion from dicom"

    // Find the 3D spect images:
    sydFindDicom jm IRACSCRR "(FOV" -m 0.3
    // Find the 2D planar image
    sydFindDicom jm ENTIER -m 300 -v 2
    // Find the CT
    sydFindDicom jm CT

    sydFindDicom jm IRACSCRR "(FOV" -m 0.3 -v1

    sydStitchDicom -v1 "init_dicom spect" `sydFindDicom mydatabase.db jm IRACSCRR "(FOV" -m 0.3`

    sydInsertImageFromDicom -v1 init_dicom  `sydFindDicom mydatabase.db jm CT`


    clitkExtractPatient -i mydatabase-data/jm/CT_178.mhd -o p.mhd -v --verboseStep
    sydInsertRoiMaskImage body 310 p.mhd
    sydCropImage 178 -l 183


---