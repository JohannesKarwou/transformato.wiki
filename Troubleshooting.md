

## Getting debug information

For the simulation:

- in the output file of your worload manager (e.g. `slurm-812311.out`)
- for the simulation: in `/intstate*/complex_out.log` or `/intstate*/waterbox_out.log` respectively

For the analysis:

- in the output file you specify when running `analysis.py`, typically some form of `analysis_*.out` 

## Error messages and common causes:

### Errors regarding restart (.rst) files:


```
FileNotFoundError: [Errno 2] No such file or directory: '/site/raid4/student4/production_transformato/tablit_24to25/run1/2oj9_tablit_struc24-2oj9_tablit_struc25-rbfe/2oj9_tablit_struc24//intst1/lig_in_complex.rst'
```
Occurs if no .rst restart file was outputted during equilibration, either due to the equilibration not running correctly (or at all) or due to no output file specified.
