These are generic compilation information. For more precise instructions, refer to the dedicated page of your system:
* [OS X](Compiling-on-OS-X)
* [Debian, Ubuntu](Compiling-on-Debian-or-Ubuntu)

Dicomifier has the following mandatory dependencies:
* Boost ([Filesystem](http://www.boost.org/doc/libs/release/libs/filesystem/), [Program options](http://www.boost.org/doc/libs/release/libs/program_options/), [Python](http://www.boost.org/doc/libs/release/libs/python/))
* [JSONCpp](https://github.com/open-source-parsers/jsoncpp)
* [log4cpp](http://log4cpp.sourceforge.net/)
* [niftilib](http://niftilib.sourceforge.net/)
* [Odil](https://github.com/lamyj/odil)
* [Qt 4](https://www.qt.io/)

The compilation system is based on [CMake](https://cmake.org/).

The following points try to summarize the different difficulties encountered while compiling Odil:
* The path to the NIfTI library must contain `nifti1.h` and not `nifti/nifti1.h`. For example, on Ubuntu 14.04, this path must be `/usr/include/nifti` and not `/usr/include`.