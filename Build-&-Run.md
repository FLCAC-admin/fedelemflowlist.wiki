Software Configuration Management (SCM)


Please refer to the User Manual (UM) and LMMD Software Configuration Management (SCM) SOP for more information.


ORD QA TRACK

SCM and version control are maintained in two SCM tools for ORD. GitHub is the primary repository for EPA developed source code and is the recommended repository for managing all code. ORD QA TRACK is another for the database file storage.


Software Version Deployment


Preferred Method Version Deployment

This section describes a step-by-step installation of the latest version update from GitHub to the user's computer.


Prerequisites
1. Python 3.6.5 or greater - https://www.python.org/downloads/ a. When installing, make sure that pip gets chosen as an additional feature.
2.The latest version of Pip. Included with Python installation.

Installation of python module

While some of the StEWI outputs can be found as .csv file in the output folder of the respective modules, use of Python permits further customization the output and the integration of the output into other Python programs.

To download, you can select the release of interest and click the Source Code in your preferred format. Unzip/decompress this file to a local folder. You can then install it by opening up a command line, navigating to that local folder If you're using the 0.9beta version, if you have navigated to the unzipped folder, this will look like


pip install -e standardizedinventories-0-9

This will install the four python libraries that are part of this package and their dependencies.

You can test the installation by opening up a Python console and entering



import stewi



import chemicalmatcher



import facilitymatcher



import stewicombo

If no error code is returned, the libraries are installed. See the example.py file for an example of the use of the module. The current version is designed to be run via an IDE (integrated development environment). Python for Windows comes with IDLE and can be used, or another IDE supporting Python can be used.
