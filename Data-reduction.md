# Data reduction

Data reduction is organized in four steps. The program will guide you in the process showing only the informations you need when you need them. You can always go back to one of the previous steps  without any consequence, but skipping a step is hardly discouraged because it usually doesn't end well.

This is the **workflow**: classify the images; relate them one another; organize the images in observations and select the tasks to run on each observation; generate lists (and scripts) needed to performe the actual reduction.

## Step 1: classify the images

Classification is done generating the `fits_list` file. The structure of this file is the following:

    FILE_NAME     TARGET_NAME     TYPE    EXPOSURE_TIME

Target names can contain blank spaces, _e.g._ NGC 4432. All rows starting with `#` are skipped. If you have it, you can simply select it in the `STEP 1` panel. If you don't have it, don't worry because the program will make it for you: just click on `Select the directory` and browse to the directory of your images. To generate it, we use the following PyRAF command:

    iraf.hselect(images="?????????.fits", fields="$I,target,typ,exptime", expr="yes", Stdout="fits_list")

As you can see, AsgredLists expects the name of the images having the form _?????????.fits_, _i.e._ the naming policy of the images produced by the Asiago Observatory (_e.g._ _IMA123456.fits_). You can generate `fits_list` yourself, if you want to, using it or using the corrispondent IRAF command:

    hselect ?????????.fits $I,target,typ,exptime yes > fits_list

and then clicking on `Select the fits_list` and browse to it. When you've done, click on `Load data` to parse the file. At this point the images are loaded to database but not related one other.

## Step 2: relate images

The objective of this phase is relating images in the proper way. The program automatically highlights flat fields, lamps, images of standard stars, images of other targets, images not properly related a.k.a. conflicts. To resolve a conflict, you need to every target image with one lamp and one standard star.

The program can attempt to resolve all conflicts or just those you haven't solved yet: click `Try to solve conflicts`.

You can: disable the images you don't want to reduce; change the type of the image; select if a given object has to be treated as a standard for the purposes of flux calibration; change the related lamp; change the related standard star.

Standard stars are automatically recognized as such cross-checking their name with the standard stars loaded on the database.

When you are satisfied click `Next` to relate images on the database.

At this point, the program will create all relations between images needed in the following phases. To do this, the program could actually use a lot of CPU and disk. Bottom line: the program could seems to freeze for a little but don't worry about it, everything is fine, just wait.

## Step 3: observations

For the purposes of this program, we define:
* a _standard_ is a **single image** of a given standard star; so, let's suppose we take two images of the star G191b2b (IMA000001.fits and IMA000002.fits): they are different _standards_;
* an _observation_ is a set of images of a given target calibrated using a given _standard_, the latter defined as above. So images of the same target calibrated with different standards are grouped in different observations.

In the following, we will talk about _standards_ as defined above and not in terms of _actual_ standard stars, unless we specify otherwise.

In this step, images are shown you grouped by target name and standard `TARGET_NAME (STANDARD_FILE_NAME)`. You can now disable observations you don't want to reduce at all and select which tasks run on a given observation.

You can notice a few things: observations which contains images with missing lamps show `wlcal` disabled; the same applies to _fcal_; if one of these conditions is verified, the observation is disabled by default. This is done to avoid errors in the data reduction: you can enable disabled check-boxes if you want to but you'll do that at your own risk.

When you're done, click `Next` to go to the final step.

## Step 4: generation of lists and scripts

Now you can: generate only lists of images usable with IRAF, generate these lists and a single PyRAF script that uses them to help you to reduce images, generate these lists and a PyRAF script for each observation. Click on `Do it` to run the task you want. If the option `Start from scrap` is checked, the program will delete all files **except raw images** and then it will proceed generating lists and scripts.

When the program has done, it will show a window listing all the files generated: if you want to, you can print this list. You can show this window again clicking on `Show generated files`

Moreover: you can open and modify the script(s) with gEdit clicking on `View script(s)`; you can generate a TODO list to help yourself during the reduction; **run the reduction script(s)** clicking on `Run script(s)`.

If you click `Run script(s)`, the generated script(s) will be executed using the running instance of PyRAF shown in the tab `Execution`.

## Execution

The script(s) can be executed outside of AsgredLists: you can launch these scripts using PyRAF directly.

If the execution is handled by AsgredLists, the program will take care of all the automatic parts of the reduction, the _stupid_ parts, if you will. Let's explain this considering how the `wlcal` task: the program will check if DS9 is running and launching it if it was closed, check the `rms` of interpolations and accept those interpolations whose `rms` is below the threshold set by the user in the `Advanced Options for PyRAF tasks`, combine monodimensional spectra, and so on.

The program will **not** do _intelligent_ things, as identify lines in the lamps, decide if accept an interpolation with a `rms` higher than the threshold anyway or reject it and re-identify the lines, extract the monodimensional spectrum, and so on.
 
The PyRAF session in the `Execution` tab is actually at your disposal, so you can work with PyRAF within AsgredLists as usual.