# Regridding Tiers
The somisana-croco repo provides three regridding tiers to assist with handling the croco output files. 
The regridding functions can easily be used using the cli provided by the repo. 
All the outputs of the cli uses CF-Compliant convention 1.8. 
When using the cli, the user has to activate the somisana_croco environment using the following command in the terminal:

```sh
conda activate somisana_croco
```

## Regridding Tier 1
Regridding tier 1 regrids all the croco variables onto rho-points of the Arakawa C-grid. 
This allows for a convenient user experience when manipulating/visualizing/plotting the model output.

```sh
python cli.py regrid_tier1 --fname /path/to/input/croco/file.nc \
                           --grdname /path/to/input/croco/grid.nc \ # Not required if grid variables are in fname
                           --dir_out /path/to/save/directory/ \
                           --Yorig YYYY \ # Not required (default will be 2000)
                           --doi_link "12.34567/SOMISANA.89101112" # Not required

```

## Regridding Tier 2
Regridding tier 2 regrids all the croco variables onto rho-points of the Arakawa C-grid. 
This allows for a convenient user experience when manipulating/visualizing/plotting the model output.
It also interpolates the croco variables at the user defined depths. If not depths are provided the code has default depths at 0,-5,-10,-20,-50,-100,-200,-500,-1000. 

```sh
python cli.py regrid_tier2 --fname /path/to/input/croco/file.nc \
                           --grdname /path/to/input/croco/grid.nc \ # Not required
                           --dir_out /path/to/save/directory/ \
                           --Yorig YYYY \ # Not required (default will be 2000)
                           --doi_link "12.34567/SOMISANA.89101112" \ # Not required
                           --depths 0,-5,-10,-100 # Not required 
```

## Regridding Tier 3
Regridding tier 3 takes the output of regrid tier 2 and interpolates the curvilinear grid onto a rectilinear grid using pythons griddata nearest neighbor interpolation routine. It interpolates the grid onto the rectilinear grid that has a grid spacing that is at default set at 0.01. The user can set this in the cli. Increasing the grid spacing decreases the resolution. Due to the interpolation routine the user is encouraged not to use the output for scientific purposes, but rather visualization. 

```sh
python cli.py regrid_tier3 --fname /path/to/input/croco/regrid_tier_2_file.nc \
                           --grdname /path/to/input/croco/grid.nc \ # Not required
                           --dir_out /path/to/save/directory/ \
                           --Yorig YYYY \ # Not required (default will be 2000)
                           --doi_link "12.34567/SOMISANA.89101112" \ # Not required
                           --spacing 0.1 # Not required
```
