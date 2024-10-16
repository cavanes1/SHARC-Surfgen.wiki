This is how to install SHARC on ARCH:

1. `wget https://github.com/sharc-md/sharc/archive/refs/tags/v3.0.2.tar.gz` downloads SHARC
2. `cd source`
3. `vi Makefile` and change GNU to Intel and mkl for ARCH
4. `ml intel/2022.2-dpcpp` load Intel module
5. `make`
6. `make install`
7. Add `source ~/sharc/bin/sharcvars.sh` to .bash_profile