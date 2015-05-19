Once syd is [[installed|install]], you need to set the SYD_PLUGIN environment variable, for example with `export SYD_PLUGIN=/my_path/build_syd/lib:${SYD_PLUGIN}`. Also, path to the executables can be added to the PATH:` export PATH=/my_path/build_syd/bin:${PATH}`. 

     sydCreateDatabase StandardDatabase bidon.db bidon -f
     sydInsert bidon.db Patient aa 1 100
     sydInsert bidon.db Patient bb 2 80
     sydInsert bidon.db Injection a Indium111 "2013-02-12 10:16" 206.43
     sydDump bidon.db 
     sydDump bidon.db Patient
     sydDump bidon.db Injection

etc ...
  