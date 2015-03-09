Information on the latest HDF5 source can be found at: http://www.hdfgroup.org/HDF5/release/obtain5.html

Here are the command line options to do a typical install of the HDF library on your linux/cygwin computer.
Check the HDF website for the latest version number.

Get the source:  (all operating systems)

```
  HVER=hdf5-1.8.13    # latest source on 2014/07/20
  wget http://www.hdfgroup.org/ftp/HDF5/current/src/$HVER.tar.gz
  tar vxfz  $HVER.tar.gz
  cd $HVER
```

Install on Linux machines:
```
  ./configure --enable-fortran --enable-cxx --prefix=/opt/hdf5
  make
  make check
  sudo make install
```
