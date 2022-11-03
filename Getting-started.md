# Overview

This wiki describes the steps to run the Pacific Herring data summaries.
The first part grabs the data from the databases and creates the tables, figures, and data for each SAR.
This is done by the [DataSummaries](https://github.com/grinnellm/DataSummaries) repo.
The second part compiles the data summary report as a PDF for each SAR.
This is done in the [Reports](https://github.com/grinnellm/Reports) repo.
Another repo is required, [HerringFunctions](https://github.com/grinnellm/HerringFunctions).
Fork or clone these repos on your machine to get started.
Put them all in the same root folder, for example "C:\[path\to\repos]\".
You will need one more folder in this root called "Data" which is **not** under version control.
Thus there should be four folders here: 

1. "C:\[path\to\repos]\DataSummaries",
1. "C:\[path\to\repos]\Reports",
1. "C:\[path\to\repos]\HerringFunctions", and
1. "C:\[path\to\repos]\Data".

Note: ask someone (me) to give you the files and folders that go in the "Data" folder.
This folder is not under version control for two reasons:
it contains data that may have privacy concerns, and
it has some very large files.

Once you have these folders you are ready to start working on the process to make the data summaries.
Note that this "set up" process can take a while, usually because of issues around MS Access drivers and 32- vs 64-bit programs.
This causes issues because the databases are 32-bit but most programs are now 64-bit by default.
We will have some problems when 32-bit versions are no longer supported.

# Steps

## Get 32-bit MS Office

This is required to link R with the databases because the herring databases use 32-bit MS Access.
To open them via R you need 32-bit drivers, which are included in 32-bit MS Office.
Get 32-bit MS Office 365 from the Software center; you may need to request this from IT.

## Get the Pacific Herring databases

Get the databases from "H:\" and copy them to "C:\[path\to\repos]\Data\Local".
Then open the frontend ("HSA_Program_v6.2.mdb"), and link the backend databases: biosamples, catch, locations, and spawn.
MS Access will give a message that the backends are not linked, and ask if you want to link them all automatically.
Click "No", and then MS Access will ask you to find the backend in your folders.
Find and link the respective backend databases on your machine, and click through the options (it can take a while).

## Get R-4.1.3 (32-bit)

Install R-4.3.1 on your machine. 
This is the last version to include a 32-bit version of R.

### RStudio

I am able to run the data summaries using RStudio version 2022.07.1+554.
Some other versions or RStudio seem to have issues connecting with the databases;
if this isn't working for you, you may have to run the data summaries in the R Gui.

## Run the data summaries

## Compile the data summary reports
