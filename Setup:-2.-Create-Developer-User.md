This Setup guid is part of a series that explains, how to setup sap mentors/sitreg on HCP.


For the development we need an User with the needed roles / authorizations.

First you have to start the SAP HANA Cockpit from the Administration Tools. This first call gives your "system" User the needed roles / authorization

![Call SAP HANA Cockpit](http://www.in-con.de/sapmentors/sitreg/sitregScreenshot004.jpg)

The User is "system", the password is the password that you provided during the database creation
![Login](http://sithh.de/sitregScreencast/sitregScreencast007.jpg)

![Needed roles are assigned](http://www.in-con.de/sapmentors/sitreg/sitregScreenshot005.jpg)

![Needed roles are assigned](http://www.in-con.de/sapmentors/sitreg/sitregScreenshot006.jpg)

After the first call you can close the SAP HANA Cockpit, it is not needed for the moment. Next open the SAP HANA Web-based Development Workbench from the Development Tools of the Database dbsitreg.
To create the Developer User go into the Security section.

![Call Security](http://www.in-con.de/sapmentors/sitreg/sitregScreenshot008.jpg)

Create a new User by right click on the User Node

![Create User](http://www.in-con.de/sapmentors/sitreg/sitregScreenshot009.jpg)

The new User needs Developer Roles. I assigned all Roles with "Developer" in it. (Feel free to correct this part)

![Assign Roles](http://www.in-con.de/sapmentors/sitreg/sitregScreenshot010.jpg)

Actually we need more Roles - ToDo Assign roles for package creation -

![Create User](http://www.in-con.de/sapmentors/sitreg/sitregScreenshot011.jpg)

According to the [Package Privilege Options](https://help.sap.com/saphelp_hanaplatform/helpdata/en/76/1d44ef49df4b57bc81ead4ac0fb6b1/content.htm) we need more privileges to create packages. Go to Package Privileges and assign the Root Package and mark all Privilegs.

![Create User](http://www.in-con.de/sapmentors/sitreg/sitregScreenshot012.jpg)
