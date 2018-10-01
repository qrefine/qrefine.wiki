# quickstart

## running tests

## example 1

## example commands

### adding dispersion (DFT-D3) or BSSE (gCP) corrections to arbitrary methods
Sometimes quantum chemistry programs do not, or insufficiently, provide the D3 dispersion or the gCP BSSE correction. This can be remedied with the `quantum.qm_addon` option:

Examples:

#### D3
adds "-D3(BJ)" to B3LYP calculations. Functional needs to parametrized and "-bj or -zero" needs to be specified:
```
qr.refine [usual options] quantum.qm_addon=dftd3 quantum.qm_addon_method="b3-lyp -bj"
```
The `qm_addon_method` string will be handed down the `dftd3` program as `-func <qm_addon_method>`

#### gcp
adds "gCP correction for HF/6-31G" to any QM results. Basis sets needs to parametrized. Will output an error if a basis is not available (overview of parameter sets available if calling "gcp -h"):
```
qr.refine [usual options] quantum.qm_addon=gcp quantum.qm_addon_method="hf/631g"
```
The `qm_addon_method` string will be handed down the `gcp` program as `-l <qm_addon_method>`

#### gCP and D3 together
If both correction should be applied at the same time (`qm_addon=gcp-d3`) then string input for each programs need to be separated by a plus (`+`) sign where the gcp string is given first:
```
qr.refine [usual options] quantum.qm_addon=gcp-d3 quantum.qm_addon_method="hf/631g+b3-lyp -bj"
```

The *dftd3* and *gcp* programs needed to be installed and can be obtained from Prof. Grimme [homepage](https://www.chemie.uni-bonn.de/pctc/mulliken-center/software)
The gCP and D3 corrections are described herein:

H. Kruse,S. Grimme J. Chem. Phys. 136 , 154101 (2012) 
DOI: [10.1063/1.3700154](https://doi.org/10.1063/1.3700154)

S. Grimme, J. Antony, S. Ehrlich, H. Krieg J. Chem. Phys. 132, 154104 (2010);
DOI: [10.1063/1.3382344](https://doi.org/10.1063/1.3382344)
