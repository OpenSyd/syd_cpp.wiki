**WARNING : NOTHING is useful yet. This is a work in progress. Please contact if interested.**

<!--
_Why should I use this library ?_
- You need image processing on biomedical images ?    
 _Yes, but it's easy with ITK !_
- But, you need to do the job on a database of images ?   
 _Well, not too hard, I can manage with, say, quick and dirty shell (or python) scripts_
- But, you also need meta data (patient weight, quantity and date of injected product, etc) ?   
 _Euh, ok, so let's create a database, then perform select operation, and get images data ... should be more or less feasible for a small study._
- Ok, but remember: your initial images are dicom ...   
_Ok, I give up._
-->
The goal of syd is to provide functionalities to help building such "study oriented" database of biomedical images for image processing tasks. 

<!-- --- title: Syd documentation -->

SYD is (could be) a C++ toolkit to help perform image processing tasks on a database of medical images in the field of Target Radionuclide Therapy, nuclear medicine. It is primarily developed to manage SPECT/CT images and perform tasks such as computing activity or integrated activity in various ROIs.

 * [[Installation|install]]
 * [[Getting started|getting_started]] (summary of use)
 * [[List of command line tools|List-of-command-line-tools]]
 * [[The standard database schema|standard_database]]
 * [[Simplified API (c++)|API]]
 * [[How to extend the standard database and make a custom database|custom_database]]
 * [[Doxygen documentation|http://opensyd.github.io/syd]]
