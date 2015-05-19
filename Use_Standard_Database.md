Once syd is [[installed|install]], you need to set the SYD_PLUGIN environment variable, for example with `export SYD_PLUGIN=/my_path/build_syd/lib:${SYD_PLUGIN}`. Also, path to the executables can be added to the PATH:` export PATH=/my_path/build_syd/bin:${PATH}`. 

     sydCreateDatabase StudyDB bidon.db bidon -f
     sydInsert bidon.db Patient zh 1 100
     sydInsert bidon.db Patient vl 2 92
     sydInsert bidon.db Patient gg 3 103
     sydInsert bidon.db Patient rc 4 50
     sydInsert bidon.db Patient lg 5 62
     sydInsert bidon.db Patient ll 6 61
  