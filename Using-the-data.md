## Content of the data file

The data is exported to text files, named after the video files. The text files have 19 columns, where the first column displays time, the contents of the next 9 columns are data with an applied median filter, and the last nine columns are unfiltered data.

- Column 1: **Time stamp**: This is the [http://developer.apple.com/library/mac/#documentation/QuickTime/RM/MovieBasics/MTEditing/I-Chapter/9TimecodeMediaHandle.html#//apple_ref/doc/uid/TP40000908-TimecodeMediaHandlerFunctions-SW1 QuickTime timecode], which is a frame-independent timecode. Each row in the text file contains data for a single video frame.

- Column 2: **X position**: The horizontal position of the center of gravity. X = 0 means that the center of gravity is located to the left in the picture

- Column 3: **Y position**: The vertical position of the center of gravity. Y = 0 means that the center of gravity is located in the bottom of the picture

- Column 4: **X velocity**: The first derivative of X position. The difference between the X[n] and X[n-1], where X is the X position (in pixels) and n is the sample index. X velocity > 0 means that the center of gravity moves to the right.

- Column 5: **Y velocity**: The first derivative of Y position. The difference between the Y[n] and Y[n-1], where Y is the Y position (in pixels) and n is the sample index. Y velocity > 0 means that the center of gravity moves upwards.

- Column 6: **Absolute velocity**: The first derivative of position. The distance component of the polar representation of X and Y velocities. Absolute velocity = √(Xvelocity^2 + Yvelocity^2).

- Column 7: **Direction**: This is the direction of the movement of the center of gravity from the previous frame to current frame.
    - Direction = 0 means a movement to the right
    - Direction = pi/2 means an upwards movement
    - Direction = -pi og pi means a movement to the left
    - Direction = -pi/2 means a downwards movement

- Column 8: **Absolute acceleration**: The second derivative of position, i.e. first derivative of absolute velocity. The difference between V[n] and V[n-1] where V is absolute velocity, and n is the sample index. This implies that if the absolute acceleration is 0, then the absolute velocity is equal in two succeding frames. If absolute acceleration is greater than 0, the speed increases.

- Column 9: **Change in direction**: This value is meant to show the angular velocity of the center of gravity. This is not properly implemented yet, as there is no compensation for the flipping between direction = pi and direction = -pi.

- Column 10: **Quantity of motion (QoM)**: A normalized value for the total movement in the current frame. QoM = 1 means that all the pixels in the video change from one picture to another, QoM = 0 means that there is no movement in the picture since the previous frame.

- Columns 11-19: unfiltered equivalents of columns 2 through 10.


# Plotting

## MS Excel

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

## OpenOffice

* Open OpenOffice and select Spreadsheet
* The text files exported from VideoAnalysis use the English-language convention of using the dot (.) as decimal separator. This may cause problems on Norwegian (and other non-English systems), where comma (,) is often used as decimal separator. To circumvent this go to Options -> Language and choose English as "locale setting". (On OSX you find Options under OpenOffice, while it is under Tools on Windows).
* Open file (File -> Open)
* Remember to choose file type "Text CSV"
* Choose delimiter "Space" and then click on Finish.

<gallery>
Image:OpenOffice-csv-language.png|Select English language
Image:OpenOffice-csv-open.png|Select Text CSV
Image:OpenOffice-csv-delimiter.png|Choose "Space" as delimiter
Image:OpenOffice-csv-values.png|Successful import
</gallery>

Plotting in OpenOffice is as easy as in Excel. Start by selecting the row(s) you want to plot, and then click on the Chart button (or use the menu). Then select the type of plot you want to create.

<gallery>
Image:OpenOffice-chart.png|Chart button
Image:OpenOffice-line-plot.png|Line plot
Image:OpenOffice-XY-plot.png|XY plot
</gallery>


## Matlab

Matlab is an advanced tool for plotting scientific data, but it also has a steep learning curve. You can use the data generated from VideoAnalysis there, but it is probably better to use the [Musical Gestures Toolbox for Matlab](https://www.uio.no/ritmo/english/research/labs/fourms/downloads/software/musicalgesturestoolbox/mgt-matlab/index.html) instead.


## Python

Python is very versatile programming language, with lots of tools for data manipulation and visualization. You can use the data generated from VideoAnalysis there, but it is probably better to use the [Musical Gestures Toolbox for Python](https://www.uio.no/ritmo/english/research/labs/fourms/downloads/software/musicalgesturestoolbox/mgt-python/index.html) instead. 
