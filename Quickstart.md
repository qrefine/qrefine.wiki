# quickstart

## running tests

    mkdir empty_directory
    cd empty_directory
    qr.test 

 or for running tests in parallel:

    qr.test --nproc=8

 or for running a single test:

    qr.test --only=14


## command syntax example

Quantum refinement using the semi-empirical method GFN2-xTB with default settings, 4 parallel processes and no clustering.

`qr.refine Model.pdb Model.mtz mode=refine engine_name=xtb quantum.nprocs=4 > qr.log`

