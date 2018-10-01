# Installation

## Phenix
Please first install PHENIX, see https://www.phenix-online.org/
 
Once you have PHENIX installed, go to the directory where you installed PHENIX.

```
 source phenix_env.sh
 phenix.python modules/cctbx_project/libtbx/auto_build/bootstrap.py --builder=qrefine
 ```
 Note: adding --nproc=N can speedup the compilation step.

 Note: you may need to use sudo depending on the permissions of your PHENIX installation.

 ###### Using the Git repository of *cctbx*.

To remain up-to-date with the changes in the *cctbx* project that contains many
of the functions used in Q|R, remove the **cctbx_project** directory in the
modules directory. The above command will clone it from *GitHub*.

## qrefine

 Clone the qrefine repo in the modules directory of the Phenix installation.
```
  phenix.python -m pip install ase
  phenix.python -m pip install JPype1
  phenix.python -m pip install pymongo
  libtbx.configure qrefine
```

## install java
point JAVA_HOME environmental variable to your java installation. 
Java version 8 is known to work with qr.refine's YOINK. It can be downloaded from here[here](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).

## QM engines
* Terachem
* Turbomole
* Gaussian
* Orca
* Molpro
* xTB

## other engines
*  ANI-1

