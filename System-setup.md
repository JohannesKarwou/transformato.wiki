**The documentation here is not yet implemented and more aspirational/for development branches**
## Restraints


**OpenMM only**

To activate automatic restraints for your ligand, add 
```
simulation:
    
    restraints: "auto"
```
to your config.yaml. This wil restrain your ligand in its original position using a harmonic potential of the form `E=0.5*k*(r-r0)²` (where  r is the current distance, r0 the initial distance, and k the force constant), applied within the centers of mass of your ligand and the surrounding protein structure, keeping these two vaguely fixed.

You may specify further keywords:

`k=5` specifies the force constant

`extremities=n` instead attaches `n` bonds to the calculated extremities of the ligand and nearby protein structures, thus cutting down on rotational freedom. The only valid value for `n` at the moment ist 2.

`shape=flatbottom` exchanges the harmonic potential underlying the restraints for a flat-bottomed one of the form `step(r-r0) * (K/2)*(r-r0)^2 `
A full command might thus look like this:

```
restraints: "auto k=10 extremities=3 shape=harmonic" 
```

It should be noted that this means that a small file called `restraints.yaml` is created in your `intst*` - folders.
These have the following structure:
```
system:
    structure:
        tlc: LIG # same as in the config.yaml, but only one structure (as only one relevant)

simulation:
    restraints: "auto" # same as in config.yaml
    ccs:  # this represents an array of your common core, upon which restraints can be applied
        - C1
        - C2
        - H2
intst:
    scaling:0.8 # for non-immediate switches, how far along the scaling is. Only relevant for harmonic potentials.
```
It is not recommended to manually edit these files, as they are automatically created for each intermediate state.


