# Ideas

## Prepare Initial Conditions
https://github.com/NOAA-EMC/global-workflow/wiki/Prepare-initial-conditions
1. Free forecast mode in automated generation is manual on some machines
2. Cold starts using chgres_cube/conversions (cloning and building from UFS_UTILS) automate
3. Fix NetCDF checksum issue
4. free-forecast and cycled forecast files to pull


# Notes
* Copies of initial conditions from the prototype runs are currently maintained on Hera, Orion, and WCOSS-Dell. The locations used are determined by parm/config/config.coupled_ic. If you need prototype ICs on another machine, please contact Walter
* The GFSv15 was implemented into production on June 12th, 2019 at 12z. The GFS was spun up ahead of that cycle and thus production output for the system is available from the 00z cycle (2019061200) and later. Production output tarballs from the prior GFSv14 system are located in the same location on HPSS but have "hps" in the name to represent that it was run on the Cray, where as the GFS now runs in production on the Dell and has "dell1" in the tarball name.
* What tarballs do I need to grab for my experiment? Tarballs from two cycles are required. The tarballs are listed below, where $CDATE is your starting cycle and $GDATE is one cycle prior.
Free-forecast:
../$CDATE/gfs_restarta.tar
../$GDATE/gdas_restartb.tar
Cycled w/EnKF:
../$CDATE/gdas_restarta.tar
../$CDATE/enkfgdas_restarta_grp##.tar (where ## is 01 through 08) (note, older tarballs may include a period between enkf and gdas: "enkf.gdas")
../$GDATE/gdas_restartb.tar
../$GDATE/enkfgdas_restartb_grp##.tar (where ## is 01 through 08) (note, older tarballs may include a period between enkf and gdas: "enkf.gdas")
Where do I put the warm-start initial conditions? Extraction should occur right inside your COMROT. You may need to rename the enkf folder (enkf.gdas.$PDY -> enkfgdas.$PDY).
