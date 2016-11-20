Some script cheats:

### To make simulated lander output:

FILENAME here is a file or list of files like auxhist4_d01... or wrfout_d01...

    viking_lander_fits/simulations/viking_lander.py FILENAME

If the FILENAME output from wrf doesn't have HGT, XLAT, XLON in it, you can use the following to get these from a wrfinput_d01 file instead:

    viking_lander_fits/simulations/viking_lander.py --use_wrfinput FILENAME

If L_S is not in the output file, you can created it from Times:

    viking_lander_fits/simulations/viking_lander.py --get_ls_from_Times FILENAME

If you want to average over intervals in the file (i.e. the output is 24 times a day and you want daily average):

    viking_lander_fits/simulations/viking_lander.py --average_over 24 FILENAME

If you have output from a non-regular lat/lon version of WRF (e.g. rotated pole) or output from MPAS, you can use a (MUCH slower) landing site location interpolator (uses scipy.interpolate.griddata) using:

    viking_lander_fits/simulations/viking_lander.py --not_simple_lat_lon FILENAME

All of these put the output in a file "mars_lander_pressure.data"

### To make plots from simulated pressure output:

    viking_lander_fits/python/plot.py plot-data LANDER_FILES --lander XXX --output YYY

where:

LANDER_FILES is the output of the prior step (so something like mars_lander_pressure.data or a list from different directories like run1/lander.data run2/lander.data etc).

XXX = vl1, vl2, msl, phx or mpf

YYY = whatever_you_want.png

e.g.:

    viking_lander_fits/python/plot.py plot-data lev53/mars_lander_pressure.data lev44/landers.data lev41/mars_lander_pressure.data --lander mpf --output all_mpf.png