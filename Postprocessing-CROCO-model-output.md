## Importing functions into your own environment

Once you've installed the library in your python environment, you should be able to get access to the functions in your own python script like this:
```sh
import crocotools_py.postprocess as post
import crocotools_py.plotting as crocplot
import crocotools_py.validation as val
```

For this tutorial we'll only need to `import crocotools_py.postprocess as post`, and then all functions in `crocotools_py/postprocess.py` are available to use in your own script via `post` e.g. `post.get_var()`.

## Extracting a variable as an xarray dataarray

The `get_var()` function does most of the heavy lifting, and is called by many other functions. Have a look at the inputs for this function inside `crocotools_py/postprocess.py`. It is basically designed to allow the user to subset the croco output in a few useful ways. The default behaviour is that all the data for a file will be extracted and returned via an xarray dataarray:
                        
```sh
import crocotools_py.postprocess as post
from datetime import datetime

# provide the CROCO files - can be a single file or it can be a file pattern, including wild cards. Alternatively `fname` can also be an xarray dataset/dataarray already extracted as part of your script.
fname=<your-croco-file(s)>

# define the time origin for the CROCO output files (it's not automatically included in the metadata!)
# important that this corresponds to Yorig used in setting up the CROCO model
ref_date = datetime(1993, 1, 1, 0, 0, 0) # important that this corresponds to Yorig used in setting up the CROCO model
da = post.get_var(fname, 'temp', ref_date = ref_date)
# note the 'time' coordinate contains the real times, which are computed using the ref_date input:
da.time.values
```

The default behaviour of `get_var()` is to use your CROCO output file to extract the grid information. If your output file does not contain the rho grid variables, `get_var()` has an optional `grdname=<your-grid-file>` input variable, which you can use to specify your croco grid file.

Extracting all the data can take a long time and can be very large, leading to insufficient memory in the case of big hindcasts so it's useful to rather extract a subset that you may want.

## Extracting a subset in space

This is done using the 'subdomain = [lon0,lon1,lat0,lat1]` optional input

```sh
subdomain=[18,19,-34.5,-34]
da = post.get_var(fname, 'temp', ref_date = ref_date, subdomain=subdomain)
```

## Extracting a subset in time

This is done using the `tstep` optional input

```sh
# you can spcify a single time-step (zero base index):
da = post.get_var(fname, 'temp', tstep = 45, ref_date = ref_date)
# a range of time-steps:
da = post.get_var(fname, 'temp', tstep = [0,45], ref_date = ref_date)
# a single datetime (the nearest available time-step is found):
da = post.get_var(fname, 'temp', tstep = datetime(1993,2,5), ref_date = ref_date)
# a range of datetimes:
da = post.get_var(fname, 'temp', tstep = [datetime(1993,1,1,12,0,0), datetime(1993,2,15,12,0,0)], ref_date = ref_date)
```

## Extracting a horizontal slice

This is done using the `level` optional input

```sh
# if 'level' >= 0, then a sigma level is extracted.
# So to extract the bottom layer:
da = post.get_var(fname, 'temp', level = 0, ref_date = ref_date)
# For the surface layer you would need to specify the length of the s_rho dimension minus 1 (due to zero based indexing)
level_surf = np.shape(post.get_var(fname, 'temp', tstep = 0))[0]-1 # many ways to skin this cat
da = post.get_var(fname, 'temp', level = level_surf, ref_date = ref_date)
# if 'level'<0 then it is assumed to be the depth below the water surface (negative downward)
# This requires vertical interpolation to the specified depth, and can take some time to compute for large datasets
# The get data at 100m depth
da = post.get_var(fname, 'temp', level = -100, ref_date = ref_date)
```

## Extracting velocity vector data

The above commands should only be used for extracting data on the 'rho' grid. The u,v components of the horizontal velocity vector are on on their own grids, and are also grid-aligned, not east-north-aligned, so they must be rotated according to the local grid angle. To handle this, we use a dedicated function `get_uv()`

```sh
da_u, da_v = post.get_uv(fname, ref_date = ref_date) # note no 'var' input by definition
# you can apply all the same subsetting as for the `get_var()` function, e.g.
da_u, da_v = post.get_uv(fname, tstep = 45, level = -100, ref_date = ref_date)
```

## Extracting time-series data

The simplest way of doing this is to just specify the `xi_rho`, `eta_rho` indices of the grid cell you want

```sh
da = post.get_var(fname, 'temp', level = level_surf, eta_rho = 50, xi_rho = 50, ref_date = ref_date)
```

But this isn't so useful, particularly for curvilinear grids. We often need to extract data for a specific coordinate e.g.

```sh
lon = 18.4
lat = -34.5
```

To do this we have a dedicated function, called `get_ts()`. E.g to extract the temperature at the provided coordinate and a depth of 100 m:

```sh
ds = post.get_ts(fname, 'temp', lon, lat, ref_date,
                 time_lims = [datetime(1993,1,1,12,0,0), datetime(1993,2,15,12,0,0)],
                 depths = -100)
```

The output is a dataset which includes both the data and the model depth at the nearest model output location to the specified coordinates. The `depths` input works the same as `level` above and `time_lims` works the same as `tstep` above (something we should probably reconcile!). If the specified depth is lower than the model bottom depth, `nans` are returned, unless you specify `default_to_bottom=True`, then the bottom layer is extracted e.g.

```sh
ds = post.get_ts(fname, 'temp', lon, lat, ref_date, depths = -10000,                                                                                  default_to_bottom=True)
```

We have a dedicated function for extracting a time-series of the horizontal velocity vectors

```sh
ds = post.get_ts_uv(fname, lon, lat, ref_date,
                 time_lims = [datetime(1993,1,1,12,0,0), datetime(1993,2,15,12,0,0)],
                 depths = -100)
```

## Extracting profile data

The `get_ts()` and `get_ts_uv()` functions will return data through the water column, depending on the 'depths' input.  If `depths` is not defined, then all sigma levels are extracted and the output dataset returns a `depth` variable which includes the depth of the sigma levels at each time-step:
                                                                                                                                     ```sh
ds = post.get_ts(fname, 'temp', lon, lat, ref_date)
```

Alternatively, you can specify your own vertical levels, in which case vertical interpolation is performed

```sh
depths = [0,-10,-100,-99999]
# if zero is contained in a list of negative numbers, then it is treated as the surface layer
# if -99999 is contained in a list of negative numbers, it is assumed to represent the bottom layer in the model
ds = post.get_ts(fname, 'temp', lon, lat, ref_date, depths = depths)
# Similarly for the velocity vectors
ds = post.get_ts_uv(fname, lon, lat, ref_date, depths = depths)
```

There is also a wrapper function which extracts multiple variables of interest into a single dataset. By default `zeta`, `temp`, `salt`, `u` and `v` are extracted, but you can add variables to the `vars` input if you like:

```sh
ds = post.get_ts_multivar(fname,lon,lat,ref_date,depths=depths)
```

## Extracting a section

Still to be implemented (any volunteers?)


