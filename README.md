# wheatcdf

> **This is a placeholder repository.** It does not contain the source code
> of the *wheatcdf* package.

*wheatcdf* is a legacy Bioconductor annotation package. Rather than being
maintained in a version-controlled source repository, it was contributed to
Bioconductor as a large, pre-built source tarball. The contents of that
tarball have not been extracted into this repository, so the package source
is not available here at this time.

The package itself remains fully available from Bioconductor:

- Package page: <https://bioconductor.org/packages/wheatcdf>
- Source tarball (Bioconductor devel, version 2.18.0):
  <https://bioconductor.org/packages/devel/data/annotation/src/contrib/wheatcdf_2.18.0.tar.gz>

To install it:

```r
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("wheatcdf")
```

## Contents of this repository

- `README.md`: this file.
- `pkg_info.json`: the package name, version, maintainer and tarball
  location, recorded
  from the Bioconductor devel annotation VIEWS file when this repository was created.

This repository reserves the name *wheatcdf* in the `bioconductor-source` organization. Its
contents may be replaced by updated information or the package source in the future.
