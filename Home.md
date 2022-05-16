TODO list:
- [ ] Switch to using the `chunk` keyword argument with [`open_mfdataset`](https://xarray.pydata.org/en/stable/generated/xarray.open_mfdataset.html) to specify the chunk size along the longitude axis in MB as opposed to an integer size.
- [ ] The spatial QQ-scale plot in the notebook should regrid the CMIP data and also have a difference panels
- [ ] `calc_adjustment`, `plot_adjustment`, `apply_adjustment` and `plot_qqscale` should all be scripts and imported into notebook
- [ ] Try a Zarr version of AGCD with more sensible chunking
- [ ] Try using papermill to submit a job on Gadi
 
