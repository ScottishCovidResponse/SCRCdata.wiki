For a dataset that is downloaded only once, filenames are written thus:

* `0.1.0.toml` 
* `0.1.0.csv`
* `0.1.0.h5`

For a dataset that is downloaded daily, filenames are written thus (named after the download date):

* `1.20200716.0.csv`
* `1.20200716.0.h5` 

If there's a bugfix to the dataset, then you'd go from `1.20200716.0.csv` to `1.20200716.1.csv`.

However if you have a completely new storage format, where you have different components and/or different formats of the components, then you go from `1.20200716.0.csv` to `2.20200716.0.csv`, because major number changes are supposed to not be backward compatible.