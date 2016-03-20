# First Run
The first thing to do is to set the IRAF home properly. To do this, launch the program and go to the `Advanced Options for PyRAF tasks` tab.

The click the `Change` button and select the `login.cl` file created by the `mkiraf` command. When you've done, click the `Save ad Default` button on the bottom of the program.

When first run, AsgredLists generates two important files in your home directory:
* **standard.list**: it is the atlas of the spectrophotometric standard stars used for Asiago Astrophysical Observatory and contains additional information used for flux calibration;
* **asgredLists.properties**: it contains the list of properties necessary to run the data reduction properly.
Both of these files are very important, therefore you shall not delete neither of them. If you delete one of both of them by accident, don't worry: they'll be recreated when AsgredLists is launched.

You're not supposed to manually modify them nor you're supposed to need to. Every due change is managed within the program. However, We will show you how to modify the `standard.list` in the Tweak page.

**asgredLists.log** is another important file, generated beside the file `asgredLists.jar`: it contains the log file of the execution. It is very important in order to fix bugs you might find along the way.