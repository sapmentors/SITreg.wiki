This step-by-step guide explains how to setup sapmentors/sitreg in your SAP HCP (HANA Cloud Platform) environment.

Prerequisits
- Access to SAP HCP with developer authorizations
- Github Account

### Create MDC Database
Goto "Database & Schemas" and click on "New"

![Database & Schemas - New](http://www.in-con.de/sapmentors/sitreg/sitregScreenshot001.jpg)

A few information about the new database are needed. 
* In this case the Database ID is "dbsitreg", but can be chosen by you. 
* Database System is "HANA MDC"
* Choose a SYSTEM User password

![Create Databse](http://www.in-con.de/sapmentors/sitreg/sitregScreenshot002.jpg)

After a few minutes the new Database should be created, as you can see in the Events

![Event Log](http://www.in-con.de/sapmentors/sitreg/sitregScreenshot003.jpg)
