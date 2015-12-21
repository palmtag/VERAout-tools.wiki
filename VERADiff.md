The "veradiff" utility will compare two different VERAOut HDF files.
The main use of this utility is for automated regression testing, but it 
does provide useful edits for users.

## Command Line Options
If you run "veradiff" without any filename, you will see instructions on how to use:
```
 usage:  veradiff.exe [file1] [file2]
```


##Default Edits

An example output comparing two VERAout H5 files is shown below.

```
 reading h5 file: wb41.h5
 reading h5 file: wb21.h5

 reading dataset: STATE_0001/keff
 reading dataset: STATE_0001/keff

 Eigenvalue comparisons
  keff1  =   1.2415818
  keff2  =   1.2405182
  diff   =     -106.36 pcm
  tol    =       10.00 pcm
 FAIL - eigenvalue difference exceeds tolerance

 reading dataset: STATE_0001/boron

 No boron comparison performed - at least one file is missing boron

 checking dataset: STATE_0001/pin_powers
 reading dataset: STATE_0001/pin_powers
 reading dataset: STATE_0001/pin_powers

 Pin Power comparisons
   number values         264
   max power1         1.0587   at (ip,jp,k,na)    4   5   1   1
   max power2         1.0589   at (ip,jp,k,na)    4   5   1   1
   ave power1         1.0000   (does not include volume weighting)
   ave power2         1.0000   (does not include volume weighting)
   max difference     0.1909 % at (ip,jp,k,na)    5   9   1   1
   rms difference     0.1014 %
   difference in max pin     0.0196 %
   tolerance =  0.50 %
 PASS - pin power difference is less than tolerance

Overall FAIL
```

This example failed and return an error code because the eigenvalue difference was larger than 10 pcm.

 