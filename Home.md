## About bitwise reproducibility

For a given setup, GETM can produce bitwise identical results (NetCDF files) independent of subdomain decomposition, provided that:

* GETM is built with appropriate compiler flags. For the Intel Fortran compiler, the default [`-fp-model fast=1` or `/fp:fast=1`](https://www.intel.com/content/www/us/en/develop/documentation/fortran-compiler-oneapi-dev-guide-and-reference/top/compiler-reference/floating-point-operations/use-the-fp-model-fp-option.html) is not suitable for this, as described [here](https://www.intel.com/content/dam/develop/external/us/en/documents/pdf/fp-consistency-121918.pdf)! Instead, `-fp-model precise` or `/fp:precise` can be used. Other `fp` options may work as well, but have not been tested.
* When using "sponge" treatment of open boundaries for tracers, open boundaries cannot be located on the outer edge (T points) of any subdomain.