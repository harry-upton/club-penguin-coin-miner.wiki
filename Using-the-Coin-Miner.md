## Using the Coin Miner

First of all, to view the parameters for running the script you can type:

> python AfkCoinMiner.py -h

into your command line.
This will bring up a list of all the parameters you can specify when running the script, The most important being the x1, y1, x2 and y2 parameters. The x1 and y1 refer to the x and y pixel of the upper left corner of the box the script will click and dig within, and similarly the x2 and y2 refer to the x and y pixel of the lower right corner.
Running the script with the most basic options may look something like this:

> python AfkCoinMiner.py 300 500 800 900

This will perform 10 iterations of digging within the box specified.

If you want to find the pixel location of your mouse position on the screen, included in this repository is a python script called _ScreenPosGetter.py_. Simply run this script and it will repeatedly print the pixel coordinates of the mouse pointer to the console.

The other optional parameters are number of iterations, the length of time the script will wait while the penguin walks in seconds, the length of the the script will wait while the penguin digs in seconds, and the minimum distance a newly selected location to dig must be from the previous location in pixels. These are defaulted to **10 iterations**, **12 seconds of dig time**, **3 seconds of walk time**, and **50 pixels minimum distance**.

Running the script with all parameters customised may look something like this:

> python AfkCoinMiner.py 300 500 800 900 -i 100 -d 4 -w 11 -m 60


