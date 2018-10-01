# overview and short description
The keywords are given as arguments to the `qr.refine` command. Python syntax is used.
E.g. to make use of the fragmentation (or clustering) approach use `qr.refine cluster.cluster=True`. If a string input (`<str>`) contains delimiters (such as brackets or spaces) the string must be withing single or double quotations (`'I am a string '`). The values of all keywords is printed at the start of the program and should be checked for correctness.
For multiple choice options the starred option is the default (e.g. `restraints = cctbx *qm`, where `qm` is the default). If no start is given for a multiple choice option, it is ignored unless a value is set. 
The selection `Auto` referres to pre-defined defaults.


## general
 - `restraints = cctbx *qm` Restraints from the phenix force-field `cctbx` or quantum chemistry `qm`
 - `max_atoms = <int>` maximum number of atoms (default `15000`)
 - `debug = <bool>` additional printout for debugging (default `False`)
 - `output_file_name_prefix = <str>` name of output file (default `None`)
 - `shared_disk = <bool>`*ToDo*  (default `True`)
 - `rst_file = <str>` *ToDo* (default `None`)
 - `dump_gradients = <str>` *ToDo* (default `None`)

## clustering
 - `cluster`
    - `charge_cutoff = float` cutoff for pointcharge interaction (default `8.0`)
    - `clustering = <bool>` turns on/off use of clustering algorithm (default `False`)
    - `charge_embedding = <bool>` *ToDo*(default `False`)
    - `two_buffers = <bool>`  *ToDo* (default `False`)
    - `maxnum_residues_in_cluster = <int>` upper limit for number of residues in a single cluster (default `15` )
    - `clustering_method = gnc *bcc` type of clustering algorithm, where `gnc` stands for *InsertName* and `bcc` for *InsertName*
    - `altloc_method = <str>` *InsertExplanation* (default `average`)

## quantum
  - `quantum`
    - `engine_name = *mopac ani torchani terachem turbomole pyscf orca gaussian xtb` select program for QM calculations
    - `charge= <int>` global charge (default `None`)
    - `basis = <str>` basis set for the QM calculation (default `Auto`)
    - `method = <str>` method for the QM calculation (default `Auto`)
    - `memory = <str>` memory for the QM program if supported by the interface (default `None`)
    - `nproc = <int>` number of parallel threads for the QM program if supported by the interface (default `None`)
    - `qm_addon = gcp dftd3 gcp-d3` allows additional calcuations of the gCP and/or DFT-D3 corrections using their stand-alone programs
    - `qm_addon_method = <str>` specifies flags for the `qm_addon`. See manual for details.
    
## refine
- refine 
  - `dry_run = <bool>` do not perform calculations, only setup steps (default `False`)
  - `sf_algorithm = *direct fft` *ToDo*
  - `refinement_target_name = *ml ls_wunit_k1` *ToDo*
  - `mode = opt *refine` select refinement or geometry optimization
  - `number_of_macro_cycles = <int> ` *ToDo* (default `1`)
  - `number_of_weight_search_cycles = <int>` *ToDo* (default `50`)
  - `number_of_refine_cycles = <int>` maximum number of refinement cycles (default `5`)
  - `number_of_micro_cycles = <int>` *ToDo* (default `50`)
  - `data_weight = <float>` *ToDo* (default `None`)
  - `max_iterations = <int>` *ToDo* (default `50`)
  - `line_search = <bool>` use line-search in L-BFGS optimizer (default `True`)
  - `stpmax = <float` *ToDo* (default `3``
  - `gradient_only = <bool>` *ToDo* (default `False`)
  - `update_all_scales = <boo>` *ToDo*(default `True`)
  - `refine_sites = <bool>` *ToDo*(default `True`)
  - `refine_adp = <bool>` *ToDo*(default `False`)
  - `restraints_weight_scale = <float>` *ToDo*(defaullt `1.0`)
  - `shake_sites = <bool>` *ToDo*(default `False`)
  - `use_convergence_test = <bool>` *ToDo*(default `True`)
  - `max_bond_rmsd = <float>` *ToDo*(default `0.03`)
  - `max_r_work_r_free_gap = <float>` *ToDo*(default `5.0`)
  - `r_tolerance = <float>` *ToDo*(default `0.001`)
  - `rmsd_tolerance = <float> ` *ToDo*(default `0.01`)
}


## parallel
- `parallel`
  - `method = *multiprocessing slurm pbs sge lsf threading` type of parallel mode.
  - `nproc = <int>` number of threads/jobs for `qr.refine` 
  - `qsub_command = <str>` submission command for the queing system if `parallel.method` is one of `pbs sge lsf`
  
