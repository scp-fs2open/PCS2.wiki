PCS2 requires two external dependencies in order to build correctly. The first of which is wxWidgets and the second is Boost.

#Building and Linking wxWidgets
If you are lucky, you can download a precompiled library package from [wxWidget's downloads page](https://www.wxwidgets.org/downloads/) that will suit your particular Operating System.

If you are not lucky, or wish to use a custom version of wxWidgets, you'll have to build and compile it from the source. The latest stable version being 3.0.2 and the previous stable version being 2.8.12 (PCS2 still currently uses 2.8, but there is an effort in upgarding to 3.0.2). TODO: Provide link to wxWidget's "building from source" tutorial

Of particular note when referencing the library directories in project files/make files, is that wxWidget's will, for example, build to the vc_dll directory unless specified. So, you may need to rename your "vc120_dll" directory to "vc_dll," or modify the project file to reference the correct directory

#Linking Boost
Boost for the most part is a header-only library, thankfully PCS2 doesn't use any of the features in boost that require building (I hope). PCS2 uses Boost version 1.55 or later.

#Library locations
TODO