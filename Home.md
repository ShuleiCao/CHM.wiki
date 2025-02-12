Welcome to the CHM wiki!

# Details about outputs and consolidation
1. Clusters are stored as `hdf5` files, one file per cluster, named by cluster ID (e.g., `1.hdf5` for a cluster with ID 1). Each file contains `associated` and `unassociated` categories, where `associated` has members associated with halos and `unassociated` has members not belonging to any resolved halo.
 
    The `associated` category organizes data by halo ID. Each halo's subgroup contains datasets of galaxy properties for associated members and attributes for the number of members and halo mass. The `unassociated` catagory has similar structure but with halo ID assigned to galaxies (usually the nearest) in the original (`gold` for Cardinal) catalog.
2. The clusters (along with `centrals` from cluster catalog) can be consolidated into one `hdf5` file with different catagories organized by cluster ID.