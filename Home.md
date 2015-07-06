**WARNING : NOTHING is useful yet. This is a work in progress. Please contact if interested.**

<!-- Why would I need syd ? -->

<!-- Because you need to perform image processing tasks (registration, segmentation, quantification etc) on biomedical images ? -->
<!--  _Ok it's "easy" with ITK !_ -->
<!-- - But what if you need to do it on a database of images ? -->
<!-- _Well, ok, I should manage with shell or python scripts_ -->
<!-- - But what if you also need several meta data (patient age, quantity and date of injected product, etc) ? -->
<!-- _Euh, oh, let's write a kind of database, then perform select operation, and get images data, should be feasible for a short study..._ -->
<!-- - Ok, but remember your initial images are dicom ... -->
<!-- _Ok, I give up._ -->


<!-- FIXME ? tentative to provide this.  -->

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
