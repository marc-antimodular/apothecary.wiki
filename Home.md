This is fork of apothecary to add features and customize formulas.
It is intended to be used with the development version of OpenFrameworks.

The first formulae I modified is opencv.sh, specifically for OSX.
It compiles with version 3.3.0 of OpenCV, with the new DNN features.
It also includes all the modules from the opencv_contrib repository.

I recommend to download a nightly version of OF, delete its "script/apothecary" folder,
and clone this repository in the "script" folder (in place of the deleted "apothecary" folder).

Then cd to "scripts/apothecary/apothecary" and compile OpenCV for ofxOpencv:

./apothecary update opencv

Then replace "addons/ofxOpenCv/libs/opencv" with the newly compiled "scripts/apothecary/opencv".

Test the new library with the OpenCV examples in "examples/computer_vision".

I will soon publish examples on how to use the new DNN features of OpenCV in OpenFrameworks.
Also an updated version of the opencv.sh formulae with support for linux64 (with CUDA support).

Enjoy!

--
Marc

