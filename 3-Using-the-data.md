VideoAnalysis generates a lot of different files: various types of videos, images, and data files:

## File structure

- _data.csv				= Quantitative data from the analysis, see below for details
- _log.txt				= General information about the analysed file and the analysis
- _stats.csv				= Basic statistics generated from the _data.txt file
- -avg.jpg/png/tif		= Average image, based on taking the average of all images in video stream
- -mavg.jpg/png/tif 		= Motion average image, based on taking the average of all motion images in video stream
- -mgx.jpg/png/tif		= Horizontal motiongram, based on averaging over each column in each motion image
- -mgy.jpg/png/tif		= Horizontal motiongram, based on averaging over each column in each motion image
- -mhi_first.jpg/png/tif	= Motion history image: displaying motion average image (mavg) on top of first video frame
- -mhi_last.jpg/png/tif	= Motion history image: displaying motion average image (mavg) on top of last video frame


## Data structure

- time			= Time code from video file. This is the [QuickTime timecode](https://developer.apple.com/library/archive/documentation/QuickTime/RM/MovieBasics/MTEditing/I-Chapter/9TimecodeMediaHandle.html#//apple_ref/doc/uid/TP40000908-TimecodeMediaHandlerFunctions-SW1), which is a frame-independent timecode. Each row in the text file contains data for a single video frame.
- time_s		= Time in seconds, calculated from QuickTime time code
- QoM 			= Quantity of motion (sum of pixels in motion image)
- HoM			= Height of motion (distance between lowest and highest pixel)
- WoM			= Width of motion (distance between leftmost and rightmost pixel)
- AoM			= Area of motion (HoM*WoM)
- CoM_x			= Centroid of motion X (spatial centre of AoM - X component)
- CoM_y			= Centroid of motion Y (spatial centre of AoM -Y component)
- BMi_x			= Bounding box miniumum X
- BMi_y			= Bounding box miniumum Y
- BMa_x			= Bounding box maximum X
- BMa_y			= Bounding box maximum Y




## Quantity of Motion

The broad field of *computer vision* is concerned with extracting useful information from video recordings.  Some basic motion features that are commonly used in music research are derived directly from the motion image. Since the motion image only shows pixels that have changed between the two last frames in a video sequence, the sum of the values of all these individual pixels will give an estimate of the *quantity of motion* (QoM). Calculating the QoM for each frame will give a numeric series that can be plotted and used as an indicator of the activity

![A plot of the quantity of motion for a 5-minute long dance sequence. The grey line is a plot of the tracked data, and the black line is a filtered version of the same data set.](figures/quantity-of-motion_640.jpg)

The *centroid of motion* (CoM) and *area of motion* (AoM) are other basic features that can easily be extracted from a motion image, and the differences between them are illustrated below. The CoM and AoM features can be used to illustrate *where* in an image the motion occurs as well the spatial displacement of motion over time.

![Illustrations of the area and centroid of body and motion.](figures/centroid-of-motion_640.jpg)


## Plotting the data
 
The exported data can be used in various programs, including spreadsheet software such as LibreOffice and Excel.

### LibreOffice

* Open LibreOffice and select Spreadsheet
* The text files exported from VideoAnalysis use the English-language convention of using the dot (.) as decimal separator. This may cause problems on Norwegian (and other non-English systems), where comma (,) is often used as decimal separator. To circumvent this go to Options -> Language and choose English as "locale setting". (On OSX you find Options under LibreOffice, while it is under Tools on Windows).
* Open file (File -> Open)
* Remember to choose file type "Text CSV"
* Choose delimiter "Space" and then click on Finish.

<gallery>
Image:LibreOffice-csv-language.png|Select English language
Image:LibreOffice-csv-open.png|Select Text CSV
Image:LibreOffice-csv-delimiter.png|Choose "Space" as delimiter
Image:LibreOffice-csv-values.png|Successful import
</gallery>

Plotting in LibreOffice is as easy as in Excel. Start by selecting the row(s) you want to plot, and then click on the Chart button (or use the menu). Then select the type of plot you want to create.

<gallery>
Image:LibreOffice-chart.png|Chart button
Image:LibreOffice-line-plot.png|Line plot
Image:LibreOffice-XY-plot.png|XY plot
</gallery>


### MS Excel

To import the text file with data:

* File -> Open: then select the file
* Original data type: choose "Delimited"
* Delimiters: choose "Space"
* If you are using an OS with settings other than UK/US you probably use comma as decimal separator. Then you should click on the "Advanced" button and choose to use . (dot) as the decimal separator. Otherwise your data will look like text strings and not numbers.

<gallery>
Image:Excel-csv-import1.png|Choose delimiter
Image:Excel-csv-import2.png|Select "Space"
Image:Excel-csv-import3.png|Choose advanced settings
Image:Excel-csv-import4.png|Select . as decimial separator
</gallery>

There are lots of ways of working with the data in a spreadsheet, and this is beyond this short guide. Often the first thing to do is to start by visualising the data. There are two types of displays that are useful for looking at movement data: time-series and XY-plots.

<gallery>
Image:Line-plot.png|Time-series line plot
Image:Position.png|XY plot of position
</gallery>

For more info about plotting you can refer to Excel's help file, or take a look at one of many [http://atom.physics.calpoly.edu/Excel/excel.html online tutorials].


### Matlab

Matlab is an advanced tool for plotting scientific data, but it also has a steep learning curve. You can use the data generated from VideoAnalysis there, but it is probably better to use the [Musical Gestures Toolbox for Matlab](https://www.uio.no/ritmo/english/research/labs/fourms/downloads/software/musicalgesturestoolbox/mgt-matlab/index.html) instead.


### Python

Python is very versatile programming language, with lots of tools for data manipulation and visualization. You can use the data generated from VideoAnalysis there, but it is probably better to use the [Musical Gestures Toolbox for Python](https://www.uio.no/ritmo/english/research/labs/fourms/downloads/software/musicalgesturestoolbox/mgt-python/index.html) instead.
