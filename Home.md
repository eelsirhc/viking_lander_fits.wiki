Welcome to the viking_lander_fits wiki!

Some script cheats:

### To make simulated lander output:

    viking_lander_fits/simulations/viking_lander.py FILENAME

If the FILENAME output from wrf doesn't have HGT, XLAT, XLON in it, you can use the following to get these from a wrfinput_d01 file instead:

    viking_lander_fits/simulations/viking_lander.py FILENAME --use_wrfinput

