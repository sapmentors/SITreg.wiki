For backup and restore we use the HANA Web Interface at the path /sap/hana/ide/catalog/.

## Backup

Open the Catalog and locate the SITREG schema. Right click on the schema name and choose Export from the context menu. In the pop-up choose **Binary** for the **Column Table Format**. Then click OK to save the zip file to your local computer.

![](images/Export.png)

## Restore

If you have an existing copy of SITREG in your HANA system, then remove the SITREG schema first the catalog. Also delete the package sitreg below the package com/sap/sapmentors using the SAP HANA Web-based Development Workbench at path /sap/hana/ide/editor/.