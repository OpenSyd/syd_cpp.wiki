

# Common option to all tools

Control the verbose with "-v":
* -v0 : no verbose
* -v1 : small verbose
* -v2 : more verbose
* -v3 : even more verbose
* -v4 : still not get it ?


# Create an empty database
    sydCreateDatabase StandardDatabase synfrizz.db synfrizz-data

- `StandardDatabase`: type of the database (define the schema, i.e. the list of tables)
- `synfrizz.db`: filename of the database (sqlite format)
- `synfrizz-data`: folder where to store the image (same path than previous filename) ; will be created


# Basic record insertion

When the table is simple (a Patient for example), it is be possible to insert a new record with: 

    sydInsert synfrizz.db Patient zh 1 100 012XYZ123

With: 
- `synfrizz.db`: filename of the database
- `Patient`: name of the table
- `zh`: name of the patient
- `1`: id of the patient in the study (not the id in the db !!)
- `100`: weight of the patient in kg
- `012XYZ123`: dicom id of the patient
- the last 2 fields are optional.

Other example: 
    sydInsert synfrizz.db Radionuclide Indium111 67.313

# Insert Dicom 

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
