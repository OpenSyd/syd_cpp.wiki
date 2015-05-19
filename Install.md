***
**Install ITK** <img src="images/itk_logo.png" width="85"> 
 * See www.itk.org
 * Work with version >= 4.5.2
 * (Use BUILD_SHARED_LIBS=ON)
 * You may want to set the env variable: `export ITK_DIR=/my_path/build-itk`

***
**Install DCMTK** <img src="images/dcmtk_logo.gif" width="48">
 * See http://dicom.offis.de/dcmtk.php.en
 * Work with version >= 3.6.0

***
**Download and compile from the source**
* `git clone https://github.com/OpenSyd/syd.git`
* `mkdir build ; cd build`
* `ccmake ../syd`  (Provide ITK_DIR, then type 'c' and 'g' to configure and generate makefiles)
* `make -j 4`
* Optional: `make test`

