## Common options to all tools

Use the option `--db <mydb.db>` to indicate the database. If not set, the environment variable ` SYD_CURRENT_DB` is used.

Control the verbose with `-v`:
* `-v0`: no verbose
* `-v1`: small verbose
* `-v2`: more verbose
* `-v3`: even more verbose
* `-v4`: still not get it ?

## Tools common to all types of databases:
* `sydCreateDatabase  <schema> <filename.db> <folder>`
* `sydInsert <table> [<arg>]`
* `sydDelete <table> <list_of_ids>`
* `sydFind <table> [<filter_pattern>] [-d for dump>] [-f print option]`
* `sydDump [<table>] [<list of ids>] [-f print option]`

## Tools for StandardDatabases:
* `sydInsertDicom          <patient> <injection> <folders>`
* `sydUpdateRadionuclide   <name>`
* `sydInsertCalibration    <image_id> <fov_ratio %>`

## Tools for Images (StandardDatabase)

All those tools have some `--tag` options to set/remove tags when creating or updating an Image.

* `sydInsertImageFromDicom            <list_of_dicom_ids>`
* `sydStitchDicom                     <list_of_dicom_ids>`
* `sydCropImage                       <list_of_image_ids>`
* `sydUpdateImageTag                  <add|rm> <tags> <list of image_ids>`
* `sydInsertDecayCorrectedImage       <list of image_ids>`
* `sydSubstituteRadionuclide          <list of image_ids>`
* `sydInsertIntegratedActivityImage   <list_image_ids>`
* `sydInsertRoiMaskImage              <roi> <dicom_id> <mask.mhd>`
* `sydInsertRoiStatistic              <roi> <image_id>`


<!---
 (future tools here)

--->

## Tools that require third party tools (experimental):
* `syd_clitkExtractPatient <list_of_image_ids>`
* `syd_elastix <config> <fixed_image_id> <moving_images_id*>`
* `syd_transformix <image_id>`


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

    sydFind DicomSerie SPECT TOMO       # <-- display only ids
    sydFind DicomSerie SPECT TOMO -d    # <-- dump records

Another example:
    sydFind Image spect -e ct -d        # <-- display image with tag 'spect' and no tag 'ct' (-e = exclude)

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

    sydInsertDicom zh In-111 myfolder/

- `zh`: name of the patient, the dicom will be associated with this patient
- `In-111`: name of an injection (must exist in the database before)
- `myfolder/`: folder to look for dicoms

The `dicom_patient_uid` of the dicoms will be compared to the one of the patient in the database. Use option `-f` to force ignoring this test and update the database with the uid read in the dicom.

### sydInsertIntegratedActivityImage

Compute integrated activity image.

Input:
- a list of images. Must be in `MBq_by_IA` unit (MB by MBq of injected activity)
- a list of fit models.

Several passes:


---
