### Notes
The keywords are given as arguments to the `qr.refine` command. Python syntax is used.
E.g. to make use of the fragmentation (or clustering) approach use `qr.refine cluster.cluster=True`. If a string input (`<str>`) contains delimiters (such as brackets or spaces) the string must be withing single or double quotations (`'I am a string '`). The values of all keywords is printed at the start of the program and should be checked for correctness.
For multiple choice options the starred option is the default (e.g. `restraints = cctbx *qm`, where `qm` is the default). If no start is given for a multiple choice option, it is ignored unless a value is set. 
The selection `Auto` refers to pre-defined defaults.

An overview of all available keywords and their explanation can be found here: [https://www.qrefine.com/qr/qrefine.html](https://www.qrefine.com/qr/qrefine.html)