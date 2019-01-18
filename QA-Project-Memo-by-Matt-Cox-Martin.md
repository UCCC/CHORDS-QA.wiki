CHORDS QA Project
Analyst: Matthew Cox-Martin
Date: October 31, 2018

Summary:
The code hosted on the “UCCC/CHORDS-QA” account on GitHub.com is designed to run SQL queries, manipulate data, and display it via a Word document.  The code is stored as a package on GitHub.com and is version controlled through Git.  As of the writing of this memo, Priority Tables 1 and 2 have been completed for the VDW_3_1 data.  
The master branch currently hosts the code for the completed package that works with this data.  There are several branches for this project that contain experimental code, or code that was designed for specific institutions.  The “with_vignette” code contains the vignette code for the package, but due to an error with devtools, this code doesn’t work.  I put the vignette in the “README.MD” file for the master branch, so this branch isn’t necessary any more unless the error with devtools is fixed and whomever is maintaining this code wants to include the vignette with the package.  The “password” branch is the package tailored for Kaiser Permanente.  Specifically, this branch allows a user to enter a user name and password to access the SQL queries.  It also contains code that fixes the table names for KP.  The “b4_new_data” code contains additions I made when the new VDW_3_2 data becomes available.  This code won’t work on the old data and because the new data wasn’t available when I wrote this code, I haven’t tested it.  Once the VDW_3_2 data become available this branch can be tested and merged back into the master branch.  The “dev” branch is the development branch where all changes can be made without interfering with the master branch.  Once the code in the dev branch has been tested, then it can be merged into the master branch.  
Please use the git log to see the changes that I made through time.  In order to contribute to this project, I would recommend having a comprehensive understanding of RMarkdown and  R packages.  I would also recommend having a basic understanding of Git and Github.com.  The README.MD file should provide a thorough explanation on how to use this package.  
My workflow for this project was:
1.	Get change request from Rachel
2.	Implement changes on “dev” branch
3.	Test code using test data
a.	Sometimes I would build the package to ensure the code works the way others will use it, but this step shouldn’t technically be necessary
4.	Once code works, merge dev branch to master branch
5.	Push master to origin
