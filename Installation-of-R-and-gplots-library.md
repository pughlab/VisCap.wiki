# Instructions for PC users to install R and dependent libraries used by VisCap

1. Download and install R-2.15.1 from the R Project for Statistical Computing website. Direct link:
http://cran.r-project.org/bin/windows/base/old/2.15.1/R-2.15.1-win.exe

2.	Once installed, run R using the shortcut created on the Windows Desktop or Start Menu.

3.	To install required libraries, run the following commands: (copy and paste)
install.packages("gplots")
install.packages("zoo")
install.packages("cluster")

4.	This will launch a series of commands to download and install “gplots “, “zoo”, “cluster” and supporting files. 
If you get the error:  
--- Please select a CRAN mirror for use in this session ---
Select USA (PA 1), USA (PA2), or USA (MD)

CRAN is a network of ftp and web servers around the world that store identical, up-to-date, versions of code and documentation for R. Please use the CRAN mirror nearest to you to minimize network load. 

5.	Exit R.

6.	To register the R installation directory with Windows, right-click the “My Computer” icon on the Windows desktop and select “Properties”.

7.	In the System Properties screen, go to the “Advanced” tab and select “Environment Variables”.

[insert screenshot here]

8.	From the “Environment Variables” screen, click the “New” button under “User variables for [ID]”.

[insert screenshot here]

9.	On the “New User Variable” screen, fill-out the two required values as follows:
Variable name:	RTERM
Variable value:	C:\Program Files\R\R-2.15.1\bin\i386\Rterm.exe

[insert screenshot here]

NOTE: “Variable value” points to the location of Rterm.exe on your computer. You may need to modify this path to suit your R installation version and location. If you do not know the location of Rterm.exe, try exploring the C:\Program Files\ folder or using the search functionality in the Windows Start Menu (Start>Search>For Files or Folders).

10.	You are now ready to run VisCap on your local computer.
