[Unofficial packages](https://github.com/lamyj/packages) exist for several Debian and Ubuntu releases. If you want to compile from scratch, please proceed as follows.

* Install [Odil](https://lamyj.github.com/). Official packages are available ([Debian](https://packages.debian.org/search?keywords=odil&searchon=sourcenames&suite=all&section=all), [Ubuntu](http://packages.ubuntu.com/search?keywords=odil&searchon=sourcenames&suite=all&section=all)), as well as [unofficial backports](https://github.com/lamyj/packages).
* Install packages: 

        apt-get install cmake pkg-config libqt4-dev liblog4cpp5-dev libboost-date-time-dev libboost-filesystem-dev libboost-python-dev libboost-program-options-dev libboost-system-dev libboost-regex-dev libjsoncpp-dev libnifti-dev zlib1g-dev python libboost-test-dev python-nose python-dateutil python-numpy
* Fetch the [latest stable version](https://github.com/lamyj/dicomifier/releases), unzip it
* From the source directory:

        mkdir build
        cd build
        cmake -D NIfTI_INCLUDE_DIR=/usr/include/nifti ..
        make

* Make sure everything compiled correctly:

        ../tests/run_tests.sh