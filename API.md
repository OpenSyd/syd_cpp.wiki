
Simplified API.


-------------------------------------------------------------------------------
# Core
## Database manager

Get instance:
    syd::DatabaseManager * manager = syd::DatabaseManager::GetInstance();
    auto & list = manager->GetDatabaseSchemas();

Create:
    syd::Database * db = manager->Create(dbtype, dbname, folder);

Read:
    syd::Database * db = manager->Read(dbname);
    syd::StandardDatabase * db = manager->Read<syd::StandardDatabase>(dbname);


## Database (base class, generic)

Get information:
    std::string s = db->GetDatabaseSchema();
    std::string s = db->GetFilename();
    std::string s = db->GetRelativeDBFolder();
    std::string s = db->GetAbsoluteDBFolder();

Basics operations are 'CRUD': Create, Read, Update and Delete.

Insert an element (with table Patient as example):
    db->Insert<Patient>(patient);
    db->Insert<Patient>(vector_of_patients); // vector of elements
    TableElement * e = db->InsertFromArg("Patient", string_vector); //FIXME

Query:
    // First, define a query
    typedef odb::query<Patient> QueryType;
    QueryType q = (QueryType::name == "toto" and QueryType::age < 20)

    db->Query<Patient>(vector_of_patients); // Get all patients
    db->Query<Patient>(q, vector_of_patients); // Get all patients matching the query
    patient = db->QueryOne(q);  // Get only one patient matching the query
    patient = db->QueryOne(id); // Get only one patient with id

    int n = db->Count(q);
    if (db->IfExist<Patient>(id)) ...

Update:
    db->Update<Patient>(patient);
    db->Update<Patient>(vector_of_patients);

Delete:
    db->Delete<Patient>(patient);
    db->Delete<Patient>(id);

Exceptions. Every access to a database can fail for one reason, you can test the result with a try/catch:
    try {
        // Here, access to the database (insert, query etc)
    }
    catch (const syd::Exception & e) {
        std::cout << e->what(); // Go here if something wrong
    }

Misc. For debug, you can access to the last SQL query with:
    std::string s = db->GetLastSQLQuery();



-------------------------------------------------------------------------------
# StandardDatabase

List of tables:
- Patient
- File
- Tag
- Injection
- DicomFile
- DicomSerie
- Timepoint
- Image

## Main class


Direct access to retrieve a patient, an injection:
    patient = db->FindPatientByNameOrStudyId("toto");
    injection = db->FindInjectionByNameOrId(patient, "Indium111");




    /// Return the folder where the dicomserie are stored
    std::string GetAbsoluteFolder(const DicomSerie & serie);

    /// Return the folder where the patient images are stored
    std::string GetAbsoluteFolder(const Patient & patient);

    // /// Simple default Dump overwritten here to select special case DumpDicom.
    // virtual void Dump(const std::vector<std::string> & args, std::ostream & os);

    /// Specific Dump for Dicom
    void DumpDicom(std::ostream & os,
                   syd::Patient & patient,
                   const std::vector<std::string> & patterns,
                   double max_time_diff);

    /// Insert a new Timepoint
    syd::Timepoint InsertTimepoint(syd::Injection & injection,
                                   syd::Tag & tag,
                                   std::vector<syd::DicomSerie> & dicoms,
                                   bool replaceTimepointFlag);

    /// Specific Dump for Timepoint
    virtual void DumpTimepoint(const std::vector<std::string> & args, std::ostream & os, bool verboseFlag=false);




# DicomBuilder



# TimepointBuilder

# ImageBuilder
