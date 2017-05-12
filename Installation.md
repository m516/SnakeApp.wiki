# Installation instructions (Eclipse):

## 1. Install EGit. 

Go to http://www.eclipse.org/egit/download/ and find the latest distribution of EGit. Follow the instructions from the site to install EGit.

    To install from this site, start up Eclipse 4.2.2 (Juno) or newer, then do:
        Help > Install New Software... >
    Copy this site's URL into Eclipse, and hit Enter.
    When the site loads, select the features to install, or click the Select All button.
    To properly resolve all dependencies, check "Contact all update sites during install to find required software"
    Click Next, agree to the license terms, and install.

## 2. Install SnakeApp

In an Eclipse application, click on "File > Import...". If EGit is properly installed, you should see a "Git" folder. Inside of it should be a "Projects from Git" option. Click that and hit next.

Now you should be able to select Clone URI or Existing Local Repository. Hit Clone URI and click next.

In the URI text box type "https://github.com/ThePowerRule/SnakeApp/" and click next.

Select the master branch and hit next.

Create a directory to store your new project.

You're done!

# Other Platforms
Although this repository will always contain the source code for SnakeApp for Eclipse users, a JAR file will be periodically released to allow SnakeApp to work on all Java development software.


