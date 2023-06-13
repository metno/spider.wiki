It is possible to mask out points and perform elaboration only on some selected grid points.

The options are:

* `master_mask` when we use the field on the master grid to mask out points in the elaboration. All NA grid points on the master grid are not used for elaboration. Note that it is possible to set to NA grid points on the master grid with the option `mastervalues_mask`
* `values_mask` is used to mask out values through thresholding on the gridded field of a specific time step.

Note that it is possible to combine the two methods. One can first mask out values based on the master grid values, then perform thresholding.
