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

# Main steps

## Get 32-bit MS Office

## Get the Pacific Herring databases

## Get R-4.1.3 (32-bit)

## Run the data summaries

## Compile the data summary reports
