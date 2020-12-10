Information on the latest HDF5 source can be found at: http://www.hdfgroup.org/HDF5/release/obtain5.html

Here are the command line options to do a typical install of the HDF library on your linux/cygwin computer.
Check the HDF website for the latest version number.

Get the source:  (all operating systems)

```
  HVER=hdf5-1.8.18    # latest source on 2017/02/17
  wget https://support.hdfgroup.org/ftp/HDF5/current18/src/$HVER.tar.gz
  tar vxfz  $HVER.tar.gz
  cd $HVER
```

```
  HVER=hdf5-1.8.21     # stable version 12/10/2020
  wget https://support.hdfgroup.org/ftp/HDF5/releases/hdf5-1.8/hdf5-1.8.21/src/$HVER.tar.gz
  tar vxfz  $HVER.tar.gz
  cd $HVER
```

Install on Linux machines:  (specify install directory with prefix version)
```
  ./configure --enable-fortran --enable-cxx --prefix=/opt/hdf5 
           --with-zlib=/cygdrive/c/usr/include,/cygdrive/c/usr/lib
```

```
  ./configure --enable-fortran --enable-cxx --prefix=/opt/hdf5
  make
  make check
  sudo make install
```

The ZLIB compression option is necessary to read MPACT restart files.

Users should confirm that they have ZLIB installed and the paths are correct.
