## Introduction
This wiki page will guide you through the process of extending Caravan to new basins. After this succeeds, you will have generated files in the same format as Caravan for basins of your choice, including ERA5-Land timeseries and basin attributes.

You will need to run the code in two Jupyter notebooks <<add links?>>. The notebooks include more explanations and have all necessary information and instructions - please use this Wiki page as a complementary resource.

## Process Overview
* The first notebook uses Google Earth Engine to process ERA5-Land images and HydroAtlas characteristics for the basins of your choice into an intermediate format.
* After running the first notebook, the output files will be stored in a directory in your personal Google Drive account. You will then need to copy those files locally.
* The second notebook locally processes the intermediate files into the final format of files, similar to the ones provided in the Caravan dataset.

## Uploading an Asset to Earth Engine
As part of the first notebook, you will need to upload to Earth Engine an "Asset", which is a shapefile including your basin polygons (see more about the format in the notebook itself). To upload an asset, you need to go to the [Earth Engine Code Editor](https://code.earthengine.google.com/).

If this is your first time using Earth Engine, you will need to sign up. Click on your Google account, and you might see the following page: 
![](https://github.com/kratzert/Caravan/blob/main/assets/need_to_register_to_ee.png)

Submit an application to use Google Earth Engine.

![](https://github.com/kratzert/Caravan/blob/main/assets/sign_up_to_ee.png)

After submitting your application, try to use the [Earth Engine Code Editor](https://code.earthengine.google.com/) again - although the approval might take time, it will usually allow you to use Earth Engine immediately.

On the Earth Engine page, to upload your shapefile as an asset, click on Assets.

![](https://github.com/kratzert/Caravan/blob/main/assets/assets_button.png)

Then, Create home folder.

![](https://github.com/kratzert/Caravan/blob/main/assets/create_home_folder.png)

Pick a name for your folder as follows (using the default is recommended).

![](https://github.com/kratzert/Caravan/blob/main/assets/ee_username.png)

After your folder is created, click on New --> Shape files. Pick a name for the asset (you will later need to copy to it to the Jupyter notebook) and upload the .shp, .dbf and .shx files. The asset might take a few minutes to upload - you can track the progress as shown in the second image under the "Tasks" menu on the top left of your screen:

![](https://github.com/kratzert/Caravan/blob/main/assets/new_and_task.png)

## Colab/Drive authentication

# Notebook 2
## Connection between first and second notebook (download all of the data to a directory etc.)
Is this already covered well enough in the High level.


https://gist.github.com/TT--/14260aef6c0e31fca5b37e7cb3c53020