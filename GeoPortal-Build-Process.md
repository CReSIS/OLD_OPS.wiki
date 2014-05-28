Building the GeoPortal means creating a directory that includes a single JavaScript file that is compiled and contains the complete application and library source. In addition and index HTML file and a resources directory are also created. The "build" is the actual directory that gets put in the web directory on the server.

## Introduction

A python script has been created to simplify the building process. To run it you must have the following installed on your local system:

[Python 2.7.6+ (Not 3)](https://www.python.org/download/releases/2.7.6/)

[Sencha Cmd (Tested at 4.0.4)](http://www.sencha.com/products/sencha-cmd/download)

## Build Types

This script will do a complete build, there are two types of builds.

**Testing Build** A testing build compiles the source and creates the complete build directory but the resulting single JavaScript file is not minimized meaning it is still human readable. This is a good way to run the build process but still be able to debug errors is they occur. A testing build should be run on a development VM, never in production.

To create a testing build call the script like this:

`python opsBuildPortal.py --testing=True`

**Production Build** A production build is the complete compiled and minimized build which is suitable for placing on the production server. ONLY production builds should ever be committed to the OPS repo.

To create a production build call the script like this:

`python opsBuildPortal.py`



