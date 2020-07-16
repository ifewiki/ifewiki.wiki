
## Downloading huge datasets
### wget
Free utility to bulk-download files from any HTTP or FTP source.

Install links can be found [here](https://www.gnu.org/software/wget/faq.html#download) _(installed by default on most Linux distributions)._

Manual can be found [here](https://www.gnu.org/software/wget/manual/wget.html).

**Linux**

Open the terminal and go to the desired save directory.

Use `$ wget [option] http://url/to/filename` to download single files from the supplied URL.

If the URL of the parent directory is supplied, wget will try to retrieve all files from this directory. In this case you need to include the options `--no-parent` and `-r`, which make wget look into all folders within the parent directory.

To only get files that match a certain pattern, you use the `-A` option followed by your expression, which can also include wildcards (*). For example:

`$ wget -r --no-parent -A '*pattern*.jpg' https://url/to/parent/directory/`

_Option `-r` retrieves the files recursively (going into subfolders up to a depth of 5)_

_Option `--no-parent` makes sure `wget` never looks for files at the same or higher level than the parent directory_

_Option `-A` lets us specify a list or expression of accepted file names or patterns. Multiple patterns can be supplied by simple separating them by a comma, i.e `-A jpg,gif`_

_Option `-i [file]` or `--input-file=[file]` lets you specify a .txt file from which to read URLS (one line per URL)_

**Windows**

- use a Unix-like command line utility such as Cygwin, then follow the same steps as for Linux

## Working with datasets 

- visualize data
- extract data
- work in R with climate data

## [Working with NetCDF](https://www.unidata.ucar.edu/software/netcdf/docs/netcdf_working_with_netcdf_files.html)

- Visualising NetCDF files with [ncview](http://meteora.ucsd.edu/~pierce/ncview_home_page.html)
- Manipulate and analyze NetCDF files with [netCDF Operator](http://nco.sourceforge.net/) 

### Resources
- [Unidata NetCDF](https://www.unidata.ucar.edu/software/netcdf/) 


