Information on the latest HDF5 source can be found at: http://www.hdfgroup.org/HDF5/release/obtain5.html

Here are the command line options to do a typical install of the HDF library on your linux/cygwin computer.
Check the HDF website for the latest version number.

Get the source:  (all operating systems)

```
  HVER=hdf5-1.8.16    # latest source on 2015/12/20
  wget http://www.hdfgroup.org/ftp/HDF5/current/src/$HVER.tar.gz
  tar vxfz  $HVER.tar.gz
  cd $HVER
```

Install on Linux machines:
```
  ./configure --enable-fortran --enable-cxx --prefix=/opt/hdf5 
           --with-zlib=/cygdrive/c/usr/include,/cygdrive/c/usr/lib
  make
  make check
  sudo make install
```

The ZLIB compression option is necessary to read MPACT restart files.

Users should confirm that they have ZLIB installed and the paths are correct.
