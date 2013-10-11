*Installation of UMAP*

This section will help you getting your system up and running. First let's discuss the different parts of the UMAP project. There are two components which are necessary, one is the SAP backend(ERP) component which is responsible for importing your generated source code into the SAP system, the second is an eclipse plugin to generate source code out of your UML model.

Due to no other possibilities we use SAPlink as a plattform to install the backend component so please make sure your system has an actual version of https://sap.assembla.com/spaces/saplink[SAPLink]. You need the https://sap.assembla.com/spaces/saplink-plugins[plugins] for tables, data elements and message classes as well.

[google](http://www.google.de)

Overview of installation steps:

1. Download the zip file containing the UMAP nugget and extract it to some folder

2. Create a development package in your SAP system (e.g. zumap)
3. Start SAPLink and import the nugget into your created package
4. Create a transformation called ZUMAP_FILE_PARSER and activate it
5. Activate your DDIC objects first 




