# Data reduction

Data reduction is organized in four steps. The program will guide you in the process showing only the informations you need when you need them. You can always go back to one of the previous steps  without any consequence, but skipping a step is hardly discouraged because it usually doesn't end well.

This is the **workflow**: classify the images; cross-relate them one another; organize the images in observations and select the tasks to run on each observation; generate lists (and scripts) needed to performe the actual reduction.

## Step 1: classify the images

Classification is done generating the `fits_list` file. The structure of this file is the following:

    FILE_NAME     TARGET_NAME     TYPE    EXPOSURE_TIME

Target names can contain blank spaces, _e.g._ NGC 4432. All rows starting with `#` are skipped. If you have it, you can simply select it in the `STEP 1` panel. If you don't have it, don't worry because the program will make it for you: just click on `Select the directory` and browse to the directory of your images. To generate it, we use the following PyRAF command:

    iraf.hselect(images="?????????.fits", fields="$I,target,typ,exptime", expr="yes", Stdout="fits_list")

You can generate `fits_list` yourself, if you want to, using it or using the corrispondent IRAF command:

    hselect ?????????.fits $I,target,typ,exptime yes > fits_list

and then clicking on `Select the fits_list` and browse to it.