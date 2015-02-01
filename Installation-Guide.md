**Installation of UMAP**

This section will help you getting your system up and running. First let's discuss the different parts of the UMAP project. There are two components which are necessary, one is the SAP backend(ERP) component which is responsible for importing your generated source code into the SAP system, the second is an eclipse plugin to generate source code out of your UML model.

Due to no other possibilities we use SAPlink as a plattform to install the backend component so please make sure your system has an actual version of [SAPLink](https://sap.assembla.com/spaces/saplink). You need the [plugins](https://sap.assembla.com/spaces/saplink-plugins) for tables, data elements and message classes as well.


**Overview of installation steps:**

1. Download the zip file containing the UMAP nugget and extract it to some folder
2. Create a development package in your SAP system (e.g. zumap)
3. Start SAPLink and import the nugget into your created package
4. Create a transformation called ZUMAP_FILE_PARSER and copy the contents of the file ZUMAP_FILE_PARSER.txt to it and activate it
5. Activate your DDIC objects first (structures and table types)
6. Activate the rest of the objects (classes and reports)
7. Install the eclipse plugin for UMAP via the update site 
8. Draw an UML generate your code, import it and feel good ;)

**Details of the installation**

First download the zip file containing the UMAP nugget. Extract it to somewhere (e.g. c:\umap). The file contains two things, the umap nugget and a text file with the simple transformation.

Next logon to your SAP system and call transaction SE80. create a new package of type development package name it e.g. zumap.

Call transaction SE38 and start up SAPLink. Import the file nugg_umap.nugg, in case of errors you are probably missing some plugins please download and install them(see top of page). Go back to SE80.

in your package containing the UMAP files create an transformation of type (s)imple transformation and name it **ZUMAP_FILE_PARSER**!! The name is important! Open the transformation in edit mode and copy&paste the contents of the file zumap_file_parser.txt to your transformation. Save and activate it.

Next Activate your DDIC objects (structures and table types).

Now activate the rest of the package, like classes and the report. Now your SAP system is prepared to import UMAP generated files.

Download and install and actual version of [eclipse](http://www.eclipse.org/downloads/). 
Under Help->Install New Software click "Add" and enter:
Name: Umap
Location: http://www.uml2abap.org/eclipse_plugin/

press ok and proceed with the installation.

Now you are ready to use UMAP :) 



