Welcome to the KpiAccelerator wiki!

The KpiAccelerator tool is designed to help engineering teams track their four post insightful KPIs. These are Lead Time, Number of Deployments, Successful Changes, and Time to Recovery.

![Home Page](https://github.com/ardliath/KpiAccelerator/blob/main/Screenshots/Home.png)

The application calculates these values from three datasources. These are added and manged through the File -> Update KPI Data menu option. These data sources are Work, Deployments, and Incidents.

### Work

To Import Work go to File -> Update KPI Data -> Work. This will open a dialog box for you to select a CSV file to import. This file should be exported from TFS, Jira, or whatever. The CSV File must have the following columns:
 - ID
 - Title
 - State
 - Created Date
 - Closed Date (can be left blank for work not yet completed)

The application will use this information to calculate it's various KPIs.

You should consider carefully the queries you use to export this data. First and foremost it should be consistent each time you update the data, however you will need to decide which Work Item lead time you are most interested in. A User Story is typically created when a Feature is refined and broken down, do you want to measure the Lead Time of the Feature or the Story? That will depend on your business case.

### Deployments

### Incidents